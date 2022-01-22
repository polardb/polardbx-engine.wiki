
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

首先根据系统预留内存量以及InnoDB BP的配置参数计算出X-Engine可用的内存量X_MEM。之后再根据X_MEM计算各模块的参数。
* 物理机 或者 ECS_规格 >= 64GB  
A_MEM =Q_MEM
* 云盘 且内存规格<64G  
A_MEM = Q_MEM - min{Q_MEM* 0.65, ((Q_MEM/16384 + 1）* 2048}

有了可用内存A_MEM之后，MySQL进程最多可以使用全局内存的70%
X_MEM = A_MEM  * 0.7 

然后其他规格相关配置参数使用X_MEM和Q_CPU做入参进行计算：

公式备注innodb_buffer_pool_size\lceil X\_MEM * 0.05\rceilxengine_block_cache_size\lceil X\_MEM * 0.4\rceilxengine_row_cache_size\lceil X\_MEM * 0.1 \rceilxengine_write_buffer_sizemin\{ max\{\lceil X\_MEM * 0.01 \rceil, 32\}, \quad 256\}最小32MB最大256MBxengine_db_write_buffer_size\lceil X\_MEM * 0.4 \rceilxengine_db_total_write_buffer_size\lceil X\_MEM * 0.4 \rceil与xengine_db_write_buffer_size相等xengine_max_total_wal_sizemax \{\lceil X\_MEM*0.5\rceil,\quad 12*1024\}xengine_base_background_compactionsmin \{ \lceil \frac{Q\_CPU}{2} \rceil, 8\}xengine_max_background_compactionsmin \{ \lceil \frac{Q\_CPU}{2} \rceil, 12\}xengine_max_background_flushesmin \{ \lceil \frac{Q\_CPU}{2} \rceil, 8\}