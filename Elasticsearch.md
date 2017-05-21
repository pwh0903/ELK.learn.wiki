# 简介
Elasticsearch是一个高可扩展性开源全文搜索和分析引擎

## 基本概念
- [官方文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/_basic_concepts.html)
### Near Realtime(NTR)
- 近乎实时的搜索平台, 延迟很低(通常一秒)

### Cluster
- 一个或多个node的集合, 一起保存全部数据, 提供索引
- Cluster通过唯一的name识别, 默认'elasticsearch'
- name很重要, node通过设置cluster name加入
- 确保不要让name重复

### Node
- node是cluster中的单个服务器, 用来存放数据和参与cluster的索引和搜索功能
- node通过name识别, 默认为随机的UUID, 可以设置
- node通过设置cluster name加入集群, 默认加入elasticsearch集群

### Index
- index是有相似特征的文件你的集合
- 比如一个index存放客户信息, 另一个index存放日志
- index通过name(必须为小写)区分

### Type
- 在一个index中, 可以定义一个或多个type
- type是index中逻辑上的分类
- 比如有一个blog的index, 里面有user type的数据和blog type的数据

### Document
- document是可被检索的基础单位
- document用JSON格式表示

### Shards&Replicas
- 在单个node上存放整个index的数据容易产生瓶颈
- 将index细分为shard可以解决这个问题, 创建index时可指定shards的数量, 每个shard有index的全部功能, 可以被放在集群的任意node上
- shard使水平扩展变为可能, 可以在多个shards上同时进行并行/分布式操作以提高性能
- replica shards作为shards的备份, 为数据提供了冗余
- replica作为shard的备份, 不能和它的源shard存放在同一node上
- 可以对所有replica进行搜索, 提高了性能

每个index都可以被分为多个shards, 每个index也可以有0个或多个replicas, index的shard和replica数在index创建时指定, 在index创建后, 可以动态更改replica数量, 但是不能更改shard数量, 默认每个index分配5个shards, 每个shard一个replica
- 每个shard是一个Lucene index, 单个Lucene index最大存放2147483519个document, 通过[_cat/shards](https://www.elastic.co/guide/en/elasticsearch/reference/current/cat-shards.html) api监控shards大小

# 安装配置
## 0. 需求
- 至少java 8
- 环境变量设置JAVA_HOME

## 1. 安装
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.4.0.rpm
rpm -i elasticsearch-5.4.0.rpm
```

## 2. 启动
- elasticsearch默认使用9200提供REST API
```
systemctl daemon-reload
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
```

## 3. 检查运行状态
```
curl -XGET 'localhost:9200/?pretty'
```

## 4.配置
- RPM包配置目录为 /etc/elasticsearch/
- elasticsearch.yml: elasticsearch的配置文件
- log4j2.properties: elasticsearch日志的配置文件
- elasticsearch自带的默认配置基本不需要修改, 大多数配置可以通过API在集群运行时修改
- 配置文件应该包含节点特定的设置, 如node.name paths...
- 或节点需要这些值来加入集群, 如cluster.name network.host...
- YMAL格式
```
path:
  data: /var/lib/elasticsearch
  logs: /var/log/elasticsearch

# 也可以用这种形式
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# 使用环境变量代替
node.name:    ${HOSTNAME}
network.host: ${ES_NETWORK_HOST}

# 提示设置
node:
  name: ${prompt.text}
```

## 日志文件配置
https://www.elastic.co/guide/en/elasticsearch/reference/current/settings.html#logging


## 重要的配置项
```
path:
  logs: /var/log/elasticsearch
  data: 
    - /var/data/elasticsearch

cluster.name: logging-prod

node.name: prod-data-2
node.name: ${HOSTNAME}

# JVM不被交换到硬盘
bootstrap.memory_lock: true

# 监听地址
network.host: 192.168.1.10

# elasticsearch自动扫描本地9300-9305端口来连接同集群的节点
# 当集群的节点在别的主机上时, 需要提供其他主机的地址
discovery.zen.ping.unicast.hosts:
  - 192.168.1.10:9300
  - 192.168.1.11 
  - seeds.mydomain.com 

# 为了组成集群, 每个有成为master节点资格的节点需要看到的集群中可以成为master节点的节点数的最小值
# 默认为1, 就是说如果一个健康的集群中有两个节点, 一个主节点, 当出现网络故障时, 这两个节点之间通信出现故障, 每个节点都能看见一个有成为master节点资格的节点(它们自己), 所以这两个节点都成为主节点, 并生成两个集群, 造成数据丢失, 这两个节点不会合并(除非重启)
# 应该把这个值设置为 (master_eligible_nodes / 2) + 1
discovery.zen.minimum_master_nodes: 2

# 可以在集群运行时动态修改这个值
curl -XPUT 'localhost:9200/_cluster/settings?pretty' -H 'Content-Type: application/json' -d'
{
  "transient": {
    "discovery.zen.minimum_master_nodes": 2
  }
}
'
```
## 5. 目录结构
https://www.elastic.co/guide/en/elasticsearch/reference/current/rpm.html#rpm-layout

## 安全设置
- 有些设置比较敏感, 简单通过系统文件权限并不能满足这种需求
- elasticsearch提供了密码保护方式 elasticsearch-keystore
```
# 创建密钥
bin/elasticsearch-keystore create

# 列出密钥的设置
bin/elasticsearch-keystore list

# 增加字符串设置, 如云插件的认证
bin/elasticsearch-keystore add the.setting.name.to.set
cat /file/containing/setting/value | bin/elasticsearch-keystore add --stdin the.setting.name.to.set

# 删除设置
bin/elasticsearch-keystore remove the.setting.name.to.remove
```

## Bootstrap检查

## 重要的系统配置
- 理想情况下, elasticsearch应该单独运行在一台服务器上并可以使用所有资源, 为了满足这一条件, 你需要配置操作系统而不是默认配置
- 下列设置必须在生产环境正确配置
- Set JVM heap size
- Disable swapping
- Increase file descriptors
- Ensure sufficient virtual memory
- Ensure sufficient threads
- 默认elasticsearch工作在开发模式, 如果上述配置有错, 会记录到log, 但是仍可以启动
- 当你配置了网络设置如 network.host, elasticsearch转为生产模式, 警告升级, 不允许node启动
```
RPM /etc/sysconfig/elasticsearch

# RPM 默认设置好了
# ulimit -n
MAX_OPEN_FILES=65536

# JVM选项
/etc/elasticsearch/jvm.options

# JVM heap大小
# 设置经验
# 1.Xms和Xms相同
# 2.更大的heap意味着可以使用更多的内存作为缓存, 可是也会增加垃圾收集的时间
# 3.Xmx大小不超过系统RAM的50%
# 4.不要将Xmx设置为高于JVM用于压缩对象指针的限制, 查看日志中如下内容保证在限制以下
# heap size [1.9gb], compressed ordinary object pointers [true]
/etc/elasticsearch/jvm.options
-Xms2g
-Xmx2g

# 关闭swapping
# 会导致垃圾收集时间变长, 节点反应时间变长甚至于集群断开连接
# 有三种方式关闭swapping, 推荐完全被关闭, 如果不行, 可以选择最小化swappiness或内存锁
# 1. 关闭所有swap文件
swapoff -a 	# 临时
vi /etc/fstab 注释掉所有含有swap的行	# 永久

# 2. swappiness
# cat /proc/sys/vm/swappiness
# vm.swappiness 设置为1, 在正常情况下不是用swap, 紧急情况下使用
# 临时
sysctl vm.swappiness=1

# 永久, 修改保存重启生效
vi /etc/sysctl.conf
vm.swappiness=1

# 3. 使用bootstrap.memory_lock
config/elasticsearch.yml
bootstrap.memory_lock: true

# 虚拟内存
# 一个进程可以使用的最大memory map areas数
# RPM默认配置好了
# 查看 sysctl vm.max_map_count
# 临时
sysctl -w vm.max_map_count=262144	

# 永久, 修改保存重启生效
vi /etc/sysctl.conf
vm.max_map_count

# 线程数 RPM默认设置好了
# 至少2048
ulimit -u 2048 
vi /etc/security/limits.conf nproc=2048
```


# 常用API
使用REST API与node/cluster交互
- 检查cluster/node/index健康,状态和统计信息
- 管理cluster/node/index中的数据和元数据
- 进行CRUD(create read update delete)和搜索操作
- 执行高级搜索指令, 如分页, 排列, 过滤, 脚本, 聚合等
## 集群健康状态
- 使用_cat API
- 返回green/yellow/red, green表示所有功能正常运行, yellow表示数据可用但是没有replicas, red表示有数据不可用
- 即便是red, 也可以提供部分功能, 但是需要尽快修复
```
curl -XGET 'localhost:9200/_cat/health?v&pretty'
```

## 节点列表
```
curl -XGET 'localhost:9200/_cat/nodes?v&pretty'
```

## indices列表
```
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```

## 创建一个index
curl -XPUT 'localhost:9200/customer?pretty&pretty'
curl -XGET 'localhost:9200/_cat/indices?v&pretty'

## 索引/查询文件
curl -XPUT 'localhost:9200/customer/external/1?pretty&pretty' -H 'Content-Type: application/json' -d'
{
  "name": "John Doe"
}
'

curl -XGET 'localhost:9200/customer/external/1?pretty&pretty'

## 删除一个索引
curl -XDELETE 'localhost:9200/customer?pretty&pretty'
curl -XGET 'localhost:9200/_cat/indices?v&pretty'

## 小结
PUT /customer
PUT /customer/external/1
{
  "name": "John Doe"
}
GET /customer/external/1
DELETE /customer

- 语法
<REST Verb> /<Index>/<Type>/<ID>



