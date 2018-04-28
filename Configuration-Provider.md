## ProviderConfig

| 属性           | 名称                    | 默认值              | 备注                                                                       |
|:--------------|:-----------------------|:-------------------|:---------------------------------------------------------------------------|
| id            | ID                     | 自动生成            |                                                                            |
| application   | 应用对象                | 空ApplicationConfig |                                                                            |
| interfaceId   | 服务接口（唯一标识元素）  |                    | 不管是普通调用和返回调用，这里都设置实际的接口类                                 |
| uniqueId      | 服务标签（唯一标识元素）  |                    |                                                                            |
| version       | 服务版本（唯一标识元素）  |                    |                                                                            |
| filterRef     | 过滤器配置实例           |                    | List                                                                       |
| filter        | 过滤器配置别名           |                    | 多个用逗号隔开                                                               |
| registry      | 服务端注册中心           |                    | List                                                                       |
| methods       | 方法级配置              |                    | Map<String, MethodConfig>                                                  |
| serialization | 序列化协议              | hessian2           |                                                                            |
| register      | 是否注册                | true               | 取决于实现，可能不生效。                                                      |
| subscribe     | 是否订阅                | true               | 取决于实现，可能不生效。                                                      |
| proxy         | 代理类型                | javassist          | 还有JDK动态代理                                                             |
| group         | 服务分组                |                    |                                                                            |
| ref           | 服务接口实现类           |                    |                                                                            |
| server        | 服务端                  |                    | List，可以一次发到多个服务端                                                  |
| delay         | 服务延迟发布时间         |                    | 服务延迟                                                                    |
| weight        | 服务静态权重             |                    |                                                                            |
| include       | 包含的方法              |                    |                                                                            |
| exclude       | 不包含的方法             |                    |                                                                            |
| dynamic       | 是否动态注册             |                    |                                                                            |
| priority      | 服务优先级              |                    |                                                                            |
| bootstrap     | 服务发布启动器           | bolt               |                                                                            |
| executor      | 自定义线程池             |                    |                                                                            |
| timeout       | 服务端执行超时时间        |                    |                                                                            |
| concurrents   | 并发执行请求             |                    | 接口下每方法的最大可并行执行请求数，配置-1关闭并发过滤器，等于0表示开启过滤但是不限制 |
| cacheRef      | 结果缓存实现类           |                    |                                                                            |
| mocakRef      | Mock实现类              |                    |                                                                            |
| mock          | 是否开启Mock            |                    |                                                                            |
| validation    | 是否开启参数验证(jsr303) |                    |                                                                            |
| compress      | 是否启动压缩             | false              |                                                                            |
| cache         | 是否启用结果缓存         | false              |                                                                            |
| parameters    | 额外属性                |                    | Map<String, String>                                                        |
  