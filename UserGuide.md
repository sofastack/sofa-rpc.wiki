# 《用户手册》
# 编程界面
## API
### 服务发布
  服务发布过程涉及到三个类`RegistryConfig`，`ServerConfig`，`ProviderConfig`。
1. RegistryConfig

```java
RegistryConfig registryConfig = new RegistryConfig()
            .setProtocol("zookeeper")
            .setAddress("127.0.0.1:2181")
```
  如上构建了一个最简单可使用的RegistryConfig。声明了服务注册中心的地址和端口是127.0.0.1:2181，协议是Zookeeper。

  2.ServerConfig
```java
 ServerConfig serverConfig = new ServerConfig()
            .setPort(8803)
            .setProtocol("bolt");
```

 如上构建了一个最简单可使用的ServerConfig。使用8803端口和bolt协议。
 3.ProviderConfig
```java
ProviderConfig<HelloWorldService> providerConfig = new ProviderConfig<HelloWorldService>()
            .setInterfaceId(HelloWorldService.class.getName())    
            .setRef(new HelloWorldServiceImpl())    
            .setServer(serverConfig)  
            .setRegistry(registryConfig);
providerConfig.export();
```
 如上构建了一个最简单可使用的ProviderConfig。声明了服务的接口，实现和ServerConfig。
 最终通过export()方法将这个服务发布出去了。
### 服务引用
服务引用涉及到两个类，`RegistryConfig` 和 `ConsumerConfig`。
```java
ConsumerConfig<HelloService> consumerConfig = new ConsumerConfig<HelloService>()
            .setInterfaceId(HelloService.class.getName())       
            .setRegistry(registryConfig);
HelloService helloService = consumerConfig.refer();
```
 如上构建了一个最简单可使用的ConsumerConfig，声明了所引用服务的接口和服务注册中心配置。
 最终通过refer()方法将这个服务引用，获取到该服务的远程调用的代理。
## SOFABoot-Starter
### 服务发布
  
### XML
### Annotation 

# 功能特性
## 服务发布
## 服务引用
## 直连调用
## 负载均衡
## 自定义 Filter
## 自定义 Router
## 链路数据透传
## 预热权重
## 预热转发
## 自动故障剔除

# 配置参考手册

