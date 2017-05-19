# 简介
- 带有实时pipeline功能的开源数据收集引擎
- 动态整合不同来源的数据, 然后规范化数据到目标位置

## 日志和指标
- 处理所有类型的日志数据
- 各种指标数据

## 安装
- java 8  JAVA_HOME

### RPM
wget https://artifacts.elastic.co/downloads/logstash/logstash-5.4.0.rpm

systemctl start logstash.service
systemctl enable logstash.service

## 运行
### 开始第一个事件
- 使用最简单的logstash pipeline
- pipeline需要两个必要元件, input/output, 一个可选元件 filter
- input从源消费数据, filter按照指定的格式修改数据, output插件将数据到目标位置
```
# -e 指定配置文件
# 从stdin读取input, 将input输出到stdout
# output自动加上时间戳和ip地址
bin/logstash -e 'input { stdin { } } output { stdout {} }'
```

### 配置filebeat发送日志到logstash
```
filebeat.prospectors:
- input_type: log
  paths:
    - /path/to/file/logstash-tutorial.log 
output.logstash:
  hosts: ["localhost:5043"]
```

### 配置logstash filebeat input
- 创建一个pipeline配置, 使用beat input插件接收beats事件
```
input {
    beats {
        port => "5043"
    }
}
filter {
    grok {
        match => { "message" => "%{COMBINEDAPACHELOG}"}
    }
}
output {
    stdout { codec => rubydebug }
}
```