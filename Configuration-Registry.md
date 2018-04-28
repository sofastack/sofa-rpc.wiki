## RegistryConfig

| 属性            | 名称                        | 默认值     | 备注                    |
|:---------------|:---------------------------|:----------|:-----------------------|
| protocol       | 协议                        | zookeeper | 目前支持zookeeper和local |
| address        | 注册中心地址                 |           | 和index属性必选一个      |
| index          | 指定注册中心寻址服务的地址     |           | 和address属性必选一个    |
| register       | 是否注册服务                 | true      |                        |
| subscribe      | 是否订阅服务                 | true      |                        |
| timeout        | 调用注册中心超时时间          | 10s       |                        |
| connectTimeout | 连接注册中心超时时间          | 20s       |                        |
| file           | local协议时使用的本地文件位置 | $HOME     |                        |