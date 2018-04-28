## ConsumerConfig

| 属性 | 名称 | 默认值 | 备注 |
|:---|:-----|:---|-----:|
| id | ID | 自动生成 |  |
| application | 应用对象 | 空ApplicationConfig |  |
| interfaceId | 服务接口（唯一标识元素） |  | 不管是普通调用和返回调用，这里都设置实际的接口类 |
| uniqueId | 服务标签（唯一标识元素） |  |  |
| version | 服务版本（唯一标识元素） |  |  |
| filterRef | 过滤器配置实例 |  | List |
| filter | 过滤器配置别名 |  | List |
| registry | 服务端注册中心 |  | List |
| methods | 方法级配置 |  | Map<String, MethodConfig> |
| serialization | 序列化协议 | hessian2 |  |
| register | 是否注册 | true | 取决于实现，可能不生效。 |
| subscribe | 是否订阅 | true | 取决于实现，可能不生效。 |
| proxy | 代理类型 | javassist | 还有JDK动态代理 |
| group | 服务分组 |  |  |
| protocol | 调用的协议 | bolt | 目前支持bolt，rest，dubbo |
| directUrl | 直连地址 |  | 直连后register |
| generic | 是否泛化调用 | false |  |
| connectTimeout | 建立连接超时时间 | 3000(cover 5000) |  |
| disconnectTimeout | 断开连接等等超时时间 | 5000(cover 10000) |  |
| cluster | 集群模式 | failover |  |
| connectionHolder | 连接管理器实现 | all |  |
| loadBalancer | 负载均衡算法 | random |  |
| lazy | 是否延迟建立长连接 | false |  |
| sticky | 是否使用粘性连接 | false | 跳过负载均衡算法使用上一个地址 |
| inJVM | 是否转为JVM调用 | true | JVM发现服务提供者，转为走本地 |
| check | 是否检查强依赖 | false | 无可用服务端启动失败 |
| heartbeat | 心跳间隔 | 30000 | 客户端给服务端发心跳间隔。取决于实现，可能不生效。 |
| reconnect | 重连间隔 | 10000 | 客户端重建端口长连接的间隔。取决于实现，可能不生效。 |
| router | 路由器配置别名 | | List |
| routerRef | 路由器配置实例 | | List |
| bootstrap | 服务引用启动器 | bolt |  |
| addressWait | 等待地址获取时间 | -1 | 取决于实现，可能不生效。 |
| timeout | 调用超时时间 | 3000(cover 5000) |  |
| retries | 失败后重试次数 | 0 | 跟集群模式有关，failover读取此参数。 |
| invokeType | 调用类型 | sync |  |
| onReturn | 并发执行请求数 | | 接口下每方法的最大可并行执行请求数，<br>配置-1关闭并发过滤器，等于0表示开启过滤但是不限制 |
| cacheRef | 结果缓存实现类 | |  |
| mocakRef | Mock实现类 | |  |
| cache | 是否启用结果缓存 | false |  |
| mock | 是否开启Mock | |  |
| validation | 是否开启参数验证 | | 基于JSR303 |
| compress | 是否启动压缩 | false |  |
| parameters | 额外属性 | | Map<String, String> |
