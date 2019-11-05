# 它山之石
## 日志采集
> * Elasicsearch 常用的实时数据采集引擎 [logstash](https://github.com/elastic/logstash) (Java Ruby)
> * 采集数据，并上报到 Logstash 或 Elasticsearch 工具 [beats](https://github.com/elastic/beats)（Go）---Filebeat
> * 使用 JSON 进行统一日志记录的日志收集服务 [fluentd](https://github.com/fluent/fluentd) (C Ruby)
## 日志传输
> * Cloudera 开发的实时日志收集系统 [flume](https://github.com/apache/flume) (Java)
>   * 缺点:每个日志队列只能发往一个下游（多使用方时日志需要发多份）
> * Facebook 开源的分布式日志收集系统 [scribe](https://github.com/facebookarchive/scribe) (C++)【推荐】OMP 使用的此组件