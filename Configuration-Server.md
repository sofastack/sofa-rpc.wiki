## ServerConfig

| id             | Id                    | 默认值                 | 备注                                                 |
|:---------------|:----------------------|:-----------------------|:----------------------------------------------------|
| protocol       | 协议                   | bolt                   | 目前支持bolt，rest，dubbo                             |
| host           | 主机                   | 0.0.0.0                |                                                     |
| port           | 端口                   | 12200                  |                                                     |
| contextPath    | 上下文路径             | /                      |                                                     |
| ioThreads      | IO线程池数             | 0                      | 取决于实现，可能不生效。例如bolt默认cpu*2。0表示自动计算。 |
| threadPoolType | 业务线程池类型          | cached                 |                                                     |
| coreThreads    | 业务线程池核心大小       | 80(override 20)        |                                                     |
| maxThreads     | 业务线程池最大值        | 400(override 200)      |                                                     |
| telnet         | 是否允许telnet         | true                   | 取决于实现，可能不生效。例如bolt不支持telnet。            |
| queueType      | 业务线程池类型          | normal                 | 另外还有优先级队列等                                   |
| queues         | 业务线程池队列          | 1000(override 0)       |                                                     |
| aliveTime      | 业务线程池存活时间       | 300000(override 60000) |                                                     |
| preStartCore   | Id                    | 自动生成                 |                                                     |
| accepts        | 最大长连接数量          | 100000                 | 取决于实现，可能不生效。                                |
| serialization  | 序列化协议             | hesisan2               |                                                     |
| virtualHost    | 虚拟主机地址            |                        | 注册到注册中心时优先使用                                |
| virtualPort    | 虚拟主机端口            |                        | 注册到注册中心时优先使用                                |
| epoll          | 使用                   | false                  | 取决于实现，可能不生效。                                |
| daemon         | 是否守护端口            | true                   | true的话随主线程退出而退出，false的话则要主动退出         |
| adaptivePort   | 是否调整端口            | false                  | 当端口被占用，自动+1进行适应                            |
| transport      | 传输层实现             | bolt (cover netty4)    | 取决于实现，可能不生效                                  |
| autoStart      | 是否自动启动端口        | true                   |                                                     |
| stopTimeout    | 优雅关闭超时时间（毫秒） | 10000(override 20000)  |                                                     |
| boundHost      | 绑定的地址             |                        | 默认取host值。                                        |
| parameters     | 额外属性               |                        | Map<String, String>                                 |
