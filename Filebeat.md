# 简介
- 是一个beat, 基于libbeat框架
- filebeat是本地日志文件的传递者
- 作为代理安装在服务器
- 监视配置的日志文件, tail日志, 发送给output

启动filebeat=> 根据设置的log paths启动对应数量的prospectors => 根据prospector定位到的日志, filebeat启动一个harvester => 每个harvester读取单个日志文件获得新内容, 然后将新的log数据发送给spooler => spooler聚合事件, 然后将聚合好的数据发送给filebeat配置的output

# 安装配置
## 0. 前提条件
- elasticsearch
- kibana
- logstash(可选)

## 1. 安装
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-5.4.0-x86_64.rpm
sudo rpm -vi filebeat-5.4.0-x86_64.rpm

## 2. 手动配置
/etc/filebeat/filebeat.yml
```
filebeat.prospectors:
- input_type: log
  paths:
    - /var/log/*.log
output.elasticsearch:
  hosts: ["192.168.1.42:9200"]

# 检查配置文件
filebeat.sh -configtest -e

# 使用logstash作为output
# 前提, 设置logstash接受beats事件
output.logstash:
  hosts: ["127.0.0.1:5044"]
```

## 3. 从elasticsearch中加载index模板
- index模板
- 推荐的index模板同filebeat一起安装, 如果接受默认的设置, filebeat在成功连接elasticsearch后自动加载模板, 如果模板已存在, 不会覆盖(除非明确配置)

### 配置加载模板
- 如果启用elasticsearch output, filebeat默认自动加载推荐的模板文件 filebeat.template.json
- 修改加载其他的模板文件
```
output.elasticsearch:
  hosts: ["localhost:9200"]
  template.name: "filebeat"
  template.path: "filebeat.template.json"
  template.overwrite: false
  # 覆盖已存在的模板
  template.overwrite: true
```

### 手动加载模板
- 如果禁用了自动加载, 需要运行命令加载模板
```
curl -H 'Content-Type: application/json' -XPUT 'http://localhost:9200/_template/filebeat' -d@/etc/filebeat/filebeat.template.json

```

## 启动filebeat
/etc/init.d/filebeat start


# 常用日志格式Quick Start
- 处于测试阶段的功能

# filebeat如何工作
- 两个主要组件: prospectors和harvesters

## harvester

## prospectors
。。。这部分未完


# 配置filebeat
- /etc/filebeat/filebeat.full.yml 示例
- 修改配置后需要重启filebeat

## filebeat prospectors
- filebeat.yml的filebeat部分指定了一个用来定位和处理日志文件的prospertors列表
```
filebeat.prospectors:
- input_type: log
  paths:
    - /var/log/apache/httpd-*.log
  document_type: apache

- input_type: log
  paths:
    - /var/log/messages
    - /var/log/*.log
```
### 选项
#### input_type
- 用作每个发布给logstash和elasticsearch事件的input_type
- log: 读取日志文件的每一行(默认)
- stdin: 读取标准输入

#### paths
- 用于抓取日志文件的路径
```
# /var/log下子目录的所有.log文件
# 不包括/var/log下的.log文件
# 不递归
/var/log/*/*.log
```

#### encoding

#### exclude_lines
- filebeat排除正则表达式匹配到的行
- 默认不排除任何行
- 如果指定了multiline, 在每个多行信息整合成一行前, 由exclude_lines过滤
- [正则表达式](https://www.elastic.co/guide/en/beats/filebeat/current/regexp-support.html)
```
# 丢弃DBG开头的行
filebeat.prospectors:
- paths:
    - /var/log/myapp/*.log
  exclude_lines: ['^DBG']
```

#### include_lines
- 只导出正则表达式匹配的行
- 默认全部导出, 对multiline的影响和exclude_lines相同
- 如果同时设置include_lines和exclude_lines, filebeat总是先include然后exclude
```
# 只导出ERR,WARN开头的行
filebeat.prospectors:
- paths:
    - /var/log/myapp/*.log
  include_lines: ['^ERR', '^WARN']
```

#### exclude_files
- filebeat忽略正则表达式匹配到的文件
- 默认不忽略任何文件

#### tags
- 标签列表, 包含在每个发布事件的tags字段
- 这里的标签会被加入一般配置中的标签
```
filebeat.prospectors:
- paths: ["/var/log/app/*.json"]
  tags: ["json"]
```

#### fields

。。。有点多 先记录重要的

#### document_type
- 事件类型, 填充output问价你的type字段, 默认log

#### multiline
- 定义filebeat处理被分成多行的长信息
- 常用于java statck traces
```
# 处理以[开头的多行数据
# filebeat将所有不以[开头的行和它们之前的以[开头的行合并
multiline.pattern: '^\['
multiline.negate: true
multiline.match: after
```
##### pattern
- 匹配的正则表达式

##### negate
- pattern是否被否认, 默认false

##### match
- filebeat在事件中如何合并匹配到的行
- after/before
- negate的设置决定了match的值
- false/after: 将连续的匹配pattern的行和前一个不匹配pattern的行合并
- false/before: 将连续的匹配pattern的行和下一个不匹配pattern的行合并
- true/after: 将连续的不匹配pattern的行和前一个匹配pattern的行合并
- true/before: 将连续的不匹配pattern的行和下一个匹配pattern的行合并

##### max_lines
- 一个事件中可以合并的最多行数, 默认500

##### timeout
- 在timeout时间后, filebeat即使没有找到新的模式来启动新事件，也会发送多行事件

##### 示例
```
# 1. java stack traces
Exception in thread "main" java.lang.IllegalStateException: A book has a null property
       at com.example.myproject.Author.getBookIds(Author.java:38)
       at com.example.myproject.Bootstrap.main(Bootstrap.java:14)
Caused by: java.lang.NullPointerException
       at com.example.myproject.Book.getId(Book.java:22)
       at com.example.myproject.Author.getBookIds(Author.java:35)
       ... 1 more

multiline.pattern: '^[[:space:]]+|^Caused by:'
multiline.negate: false
multiline.match: after

# 2. Line Continuations
printf ("%10.10ld  \t %10.10ld \t %s\
  %f", w, x, y, z );

multiline.pattern: '\\$'
multiline.negate: false
multiline.match: before

# 3. 时间戳
[2015-08-24 11:49:14,389][INFO ][env                      ] [Letha] using [1] data paths, mounts [[/
(/dev/disk1)]], net usable_space [34.5gb], net total_space [118.9gb], types [hfs]

multiline.pattern: '^\[[0-9]{4}-[0-9]{2}-[0-9]{2}'
multiline.negate: true
multiline.match: after
```

# Logstash Output
- 通过lumberjack协议(tcp)将事件直接发送到logstash
```
output.logstash:
  hosts: ["localhost:5044"]
```

## 访问元数据字段
- 每个发送到logstash的事件包括以下元数据字段
- 可以使用logstash索引和过滤
```
{
    ...
    "@metadata": { 
      "beat": "filebeat", 
      "type": "<event type>" 
    }
}
```
- 可以在logstash的config文件中通过访问元数据动态的设置值
```
input {
  beats {
    port => 5044
  }
}

output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "%{[@metadata][beat]}-%{+YYYY.MM.dd}" 
    document_type => "%{[@metadata][type]}" 
  }
}
```

## 选项
### enabled

### hosts
- 用来连接的logstash服务器列表
- 如果有多个服务器却不用负载均衡, 随机(没有设置优先级)选取一个服务器, 如果这个服务器不可达, 再随机选取另一个

### compression_level
- gzip压缩等级, 1-9, 9为压缩率最高, 默认为3
- 提高等级可以减少带宽压力, 增加cpu压力

### worker
- 每个配置好的主机用来将事件发布到logstash的workers数量
- 与负载均衡配合使用

### loadbalance
```
output.logstash:
  hosts: ["localhost:5044", "localhost:5045"]
  loadbalance: true
  index: filebeat
```

### pipelining
