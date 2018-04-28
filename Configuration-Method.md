## MethodConfig

| 属性 | 名称 | 默认值 | 备注 |
| :--- | :--- | :--- | :---|
| name | 方法名 |  |  |
| timeout | 调用超时时间 | null |  |
| retries | 失败后重试次数 | null |  |
| invokeType | 调用类型 | null |  |
| validation | 是否开启参数验证 | null | 基于JSR303 |
| onReturn | 返回时调用的SofaResponseCallback | null | 用于实现Callback等 |
| concurrent | 并发执行请求数 | null | 接口下每方法的最大可并行执行请求数，配置-1关闭并发过滤器，等于0表示开启过滤但是不限制。 |
| validation | 是否开启参数验证 | null |  |
| compress | 是否启动压缩 | null |  |
| parameters | 额外属性 |  | Map<String, String> |

