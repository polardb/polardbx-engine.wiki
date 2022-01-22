
## 背景
X-Engine 引擎由于架构及实现的不同，其对内存和 CPU 的配置需求与 InnoDB 引擎是不兼容的。在部署时，需要根据线上实例规格，给出对应的 X-Engine 配置参数模板。
阿里云目前线上不同的 RDS 实例规格多达 168种（📎RDS_实例规格.xlsx）。其中CPU-内存-磁盘空间三个配置的相互关系如下图所示
![rds_cpu_memory_disk](./images/rds_cpu_memory_disk.png)
由于部分 RDS 实例的磁盘空间是弹性的，即没有初始购买空间限制。而最小规格的RDS实例磁盘空间从20GB起步，因此在现有规格 RDS 磁盘空间对 X-Engine 的运行稳定性没有限制。我们只考虑CPU和内存大小这两个规格参数，发现目前 RDS 实例，其内存配置和 CPU 配置有这样的三种关系
* （1）MemorySize (GB) = 2 * CPUCores
* （2）MemorySize = 4 * CPUCores
* （3）MemorySize = 8 * CPUCores
同系列实例中，越大的实例，单位 CPU 对应更大的内存空间。为了让用户能够从升级实例规格中感受到性能的提升，在 workload 不变，内存不变的情况下，应该减缓后台flush/compaction线程的增加速度，倾向于让更多的数据留在内存，减少 由 IO 操作增加造成的 CPU idle。更准确的调度，需要根据用户的实际 workload 来决定。
![rds_cpu_memory_disk](./images/rds_cpu_memory_disk.png)
## 假想 workload
因为不清楚云上用户的具体 workload，以云客户在测试数据库时习惯使用的 sysbench 为假想 workload 进行设置。实际 workload 很有可能和如下的点读密集型 workload 是相似的。
* Workload 构成：sysbench 的读写混合分别有1份的delete_insert, distinct_ranges, index_updates, non_index_updates, order_ranges，和 10 份的 point_selects。点读占比在 95% 以上。
* 数据分布：sysbench 默认的 special 分布，定义了一些热点数据，反复访问，其他数据则较冷，属于一中试图模仿用户行为的分布。这种分布对 disk 压力较小，对内存大小比较敏感，属于有较强 skew 的分布，对 X-Engine 还是比较友好的。
* 局部性：每一条 sysbench statement 在生成时都会独立的获取一个随机数，所以实际上 statement 之间是没有时间局部性的，只有由 special 分布带来的空间局部性。也就是说读并不会更容易读到刚刚写入 memtable 的数据。
综上，默认配置可以考虑如下配置倾向：
memtable 稍微少一些，cache 大一些，更多 memory 给 cache。
row cache 稍微多一些，block cache 少一些，为点读服务。
线程数的配置按照集团现行习惯来。
因为读非常多，所以性能对flush/compaction是不敏感的。
## X-Engine内存及线程参数
### 入参变量定义：
* Q_MEM: 系统规格内存
* Q_CPU：系统规格CPU数
* A_MEM:  X-Engine 与 InnoDB 合计可以使用的内存量
* X_MEM: X-Engine引擎最大可用BP量
### 参数计算公式
注:内存计算单位均为MB
~
首先根据系统预留内存量以及InnoDB BP的配置参数计算出X-Engine可用的内存量X_MEM。之后再根据X_MEM计算各模块的参数。
* 物理机 或者 ECS_规格 >= 64GB  
A_MEM =Q_MEM
* 云盘 且内存规格<64G  
A_MEM = Q_MEM - min{Q_MEM* 0.65, ((Q_MEM/16384 + 1）* 2048}

有了可用内存A_MEM之后，MySQL进程最多可以使用全局内存的70%
X_MEM = A_MEM  * 0.7 

然后其他规格相关配置参数使用X_MEM和Q_CPU做入参进行计算：
![mysql_xengine_parameters](./images/rds_xengine_parameter.jpg)

## 模板mysql配置文件

```
[mysqld]
port = 8880
socket                   = /u01/beilou/local/8880/run/mysql.sock
pid-file                 = /u01/beilou/local/8880/run/mysqld.pid
datadir = /u01/beilou/local/8880/data
tmpdir = /u01/beilou/local/8880/data
back_log = 3000
character_set_server = utf8
max_connect_errors = 100
max_connections = 5520
max_user_connections = 5520
max_heap_table_size = 67108864
max_allowed_packet = 1024M
#max_binlog_size = 500M
thread_stack = 262144
interactive_timeout = 7200
wait_timeout = 86400
sort_buffer_size = 848KB
read_buffer_size = 848KB
read_rnd_buffer_size = 432KB
join_buffer_size = 432KB
net_buffer_length = 16384
thread_cache_size = 100
ft_min_word_len = 4
transaction_isolation = READ-COMMITTED
tmp_table_size = 2097152
table_open_cache = 2000
skip_name_resolve
skip_ssl
core-file
lower_case_table_names = 1
log_bin_trust_function_creators = 1
log-bin = /u01/beilou/local/8880/data/mysql-bin.log
log-bin-index = /u01/beilou/local/8880/data/master-log-bin.index
log-error = /u01/beilou/local/8880/data/master-error.log
relay-log = /u01/beilou/local/8880/data/slave-relay.log
relay-log-info-file = /u01/beilou/local/8880/data/slave-relay-log.info
relay-log-index = /u01/beilou/local/8880/data/slave-relay-log.index
master-info-file = /u01/beilou/local/8880/data/master.info
log-slave-updates = 1
skip_log_bin = 1
#binlog_cache_size = 2048KB
#sync_binlog = 1
slow_query_log_file = /u01/beilou/local/8880/data/slow_query.log
slow_query_log = ON
log_output = TABLE
long_query_time = 1
#binlog_format = ROW
auto_increment_increment = 1
auto_increment_offset = 1
slave_net_timeout = 60
key_buffer_size = 16M
bulk_insert_buffer_size = 4194304
myisam_sort_buffer_size = 262144
myisam_max_sort_file_size = 2048K
myisam_repair_threads = 1
myisam_recover_options = FORCE
innodb_data_home_dir = /u01/beilou/local/8880/data
innodb_log_group_home_dir = /u01/beilou/local/8880/data
innodb_buffer_pool_size = 24576M
innodb_data_file_path = ibdata1:200M:autoextend
innodb_file_per_table
innodb_flush_log_at_trx_commit = 1
innodb_log_buffer_size = 8M
innodb_log_file_size = 1500M
innodb_log_files_in_group = 2
innodb_max_dirty_pages_pct = 75
innodb_flush_method = O_DIRECT
innodb_lock_wait_timeout = 50
innodb_doublewrite = 1
innodb_rollback_on_timeout = OFF
innodb_autoinc_lock_mode = 2
innodb_read_io_threads = 4
innodb_write_io_threads = 4
innodb_io_capacity = 2000
innodb_purge_threads = 1
master_info_repository = TABLE
relay_log_info_repository = TABLE
default-authentication-plugin = mysql_native_password
concurrent_insert = 1
log-slow-admin-statements
innodb_stats_on_metadata = OFF
innodb_thread_concurrency = 0
innodb_sync_spin_loops = 100
innodb_spin_wait_delay = 30
default_storage_engine = InnoDB
open_files_limit = 65535
gtid_mode = ON
enforce-gtid-consistency = 1
loose_performance_schema = off
loose_binlog_order_commits = OFF
innodb_ft_max_token_size = 84
log_bin_use_v1_row_events = 1
innodb_flush_sync = ON
innodb_purge_rseg_truncate_frequency = 128
innodb_flush_neighbors = 1
innodb_stats_method = nulls_equal
max_join_size = 18446744073709551615
innodb_thread_sleep_delay = 10000
innodb_compression_failure_threshold_pct = 5
innodb_sync_array_size = 1
innodb_adaptive_flushing_lwm = 10
innodb_change_buffer_max_size = 25
innodb_data_file_purge_interval = 100
innodb_ft_enable_stopword = ON
innodb_monitor_disable =
innodb_print_all_deadlocks = OFF
innodb_data_file_purge = ON
innodb_ft_enable_diag_print = OFF
innodb_log_checksums = ON
innodb_buffer_pool_load_at_startup = ON
innodb_max_purge_lag_delay = 0
innodb_data_file_purge_max_size = 128
innodb_page_cleaners = 1
innodb_max_purge_lag = 0
innodb_adaptive_max_sleep_delay = 150000
innodb_old_blocks_pct = 37
innodb_buffer_pool_dump_pct = 25
innodb_concurrency_tickets = 5000
innodb_buffer_pool_dump_at_shutdown = ON
innodb_stats_persistent = ON
innodb_use_native_aio = 0
innodb_status_output_locks = OFF
innodb_rollback_segments = 128
net_write_timeout = 60
innodb_ft_total_cache_size = 640000000
innodb_random_read_ahead = OFF
inner_schema_list =
innodb_open_files = 3000
innodb_change_buffering = all
performance_point_lock_rwlock_enabled = ON
innodb_old_blocks_time = 1000
innodb_max_dirty_pages_pct_lwm = 0
innodb_sort_buffer_size = 1048576
innodb_lru_scan_depth = 1024
innodb_stats_transient_sample_pages = 8
innodb_compression_level = 6
loose_optimizer_switch = index_merge=on,index_merge_union=on,index_merge_sort_union=on,index_merge_intersection=on,engine_condition_pushdown=on,index_condition_pushdown=on,mrr=on,mrr_cost_based=on,block_nested_loop=on,batched_key_access=off,materialization=on,semijoin=on,loosescan=on,firstmatch=on,subquery_materialization_cost_based=on,use_index_extensions=on
innodb_disable_sort_file_cache = ON
innodb_online_alter_log_max_size = 134217728
innodb_buffer_pool_instances = 1
innodb_autoextend_increment = 64
innodb_commit_concurrency = 0
innodb_ft_num_word_optimize = 2000
innodb_ft_result_cache_limit = 2000000000
slave_parallel_type = LOGICAL_CLOCK
performance_schema = ON
innodb_ft_min_token_size = 3
innodb_checksum_algorithm = crc32
innodb_optimize_fulltext_only = OFF
innodb_strict_mode = OFF
innodb_adaptive_flushing = ON
innodb_log_compressed_pages = OFF
autocommit = ON
default_time_zone = SYSTEM
slave_exec_mode = strict
sql_mode = ''
table_open_cache_instances = 32
table_open_cache=65536
innodb_ft_sort_pll_degree = 2
innodb_table_locks = ON
inner_user_list =
innodb_ft_cache_size = 8000000
innodb_stats_auto_recalc = ON
innodb_status_output = OFF
innodb_compression_pad_pct_max = 50
innodb_adaptive_hash_index = ON
innodb_stats_persistent_sample_pages = 20
innodb_purge_batch_size = 300
innodb_io_capacity_max = 4000
innodb_max_undo_log_size = 1073741824
innodb_deadlock_detect = ON

xengine=1

xengine_datadir=/u01/beilou/local/8880/data/xengine
xengine_wal_dir=/u01/beilou/local/8880/data/xengine

#memory & cache
xengine_db_write_buffer_size=512G
xengine_db_total_write_buffer_size=512G
xengine_block_cache_size=256G
xengine_row_cache_size=0
xengine_block_size=16384
xengine_max_total_wal_size=1024G

#write buffer
xengine_write_buffer_size=256M
xengine_max_write_buffer_number=10
xengine_max_write_buffer_number_to_maintain=10
xengine_min_write_buffer_number_to_merge=10
#xengine_arena_block_size=32768


#data durability property
xengine_flush_log_at_trx_commit=1
xengine_enable_2pc=0

#transaction pipline performance
xengine_batch_group_slot_array_size=16
xengine_batch_group_max_group_size=8
xengine_batch_group_max_leader_wait_time_us=50

#compaciton
xengine_level0_file_num_compaction_trigger=64
xengine_level0_layer_num_compaction_trigger=8
xengine_level1_extents_major_compaction_trigger=1000
xengine_disable_auto_compactions=false
xengine_level2_usage_percent=70
xengine_flush_delete_percent=70
xengine_compaction_delete_percent=50
xengine_flush_delete_percent_trigger=700000
xengine_flush_delete_record_trigger=700000
xengine_scan_add_blocks_limit=100
xengine_compression_per_level=kNoCompression:kZSTD:kZSTD

xengine_max_background_compactions=12
xengine_max_background_flushes=12
xengine_max_background_dumps=2

[mysqldump]
quick
max_allowed_packet = 64M


[myisamchk]
key_buffer = 512M
sort_buffer_size = 512M
read_buffer = 8M
write_buffer = 8M

[mysqlhotcopy]
interactive-timeout

[mysqld_safe]
user = mysql
basedir = /u01/beilou/local/8880

[mysql_install_db]
basedir = /u01/beilou/local/8880
```