# 基本特性

## 服务发布
服务发布如上编程界面所示。其中一些特性如下：

* 同一服务发布多种协议
如下构建多个 ServerConfig 设置给 ProviderConfig 。在 SOFABoot 环境中配置多个 binding 即可。
```java
 List<ServerConfig> serverConfigs = new ArrayList<ServerConfig>();
 serverConfigs.add(serverConfigA);
 serverConfigs.add(serverConfigB);
 
 providerConfig.setServer(serverConfigs);
```
```xml
<sofa:service ref="sampleFacadeImpl" interface="com.alipay.sofa.rpc.bean.SampleFacade">
    <sofa:binding.bolt/>
    <sofa:binding.rest/>
    <sofa:binding.dubbo/>
</sofa:service>
```

* 同一服务注册多个注册中心。
如下构建多个多个 RegistryConfig 设置给 ProviderConfig 。
```java
List<RegistryConfig> registryConfigs = new ArrayList<RegistryConfig>();
registryConfigs.add(registryA);
registryConfigs.add(registryB);

providerConfig.setRegistry(registryConfigs);
```

* 方法级参数设置。
API 方式中，使用相应的对象 set 方法即可为其设置参数。特别说明的是 SOFARPC 提供了 MethodConfig 进行方法级别的参数设置，如下：
```java
MethodConfig methodConfigA = new MethodConfig();
MethodConfig methodConfigB = new MethodConfig();

List<MethodConfig> methodConfigs = new ArrayList<MethodConfig>();
methodConfigs.add(methodConfigA);
methodConfigs.add(methodConfigB);
        
providerConfig.setMethods(methodConfigs);
```
在 SOFABoot 环境中如下设置：
```xml
<sofa:reference id="personReferenceBolt" interface="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonService" local-first="false">
    <sofa:binding.bolt>
        <sofa:global-attrs timeout="3000" address-wait-time="2000"/>  <!-- 调用超时；地址等待时间。 -->
        <sofa:route target-url="127.0.0.1:22000"/>  <!-- 直连地址 -->
        <sofa:method name="sayName" timeout="3000"/> <!-- 方法级别配置 -->
    </sofa:binding.bolt>
</sofa:reference>
```

## 服务引用
服务发布如上编程界面所示，参数和注册中心设置等同服务发布类似。需要注意的是一个服务引用只能使用一种协议。服务引用提供了多种调用方式：

| 调用方式  | 类型 | 说明                                                             |
|:---------|:----|:-----------------------------------------------------------------|
| sync     | 同步 | 默认调用方式。                                                     |
| future   | 异步 | 调用后，消费方马上返回，当消费方需要结果的时候，需要消费方主动去获取数据。 |
| callback | 异步 | 消费方提供一个回调接口，当提供方返回后， SOFA-RPC 会执行回调接口。       |
| oneway   | 异步 | 消费方发送请求后，直接返回，忽略提供方的处理结果。                      |

API使用方式如下。
```java
ConsumerConfig<HelloService> consumer = new ConsumerConfig<HelloService>()    
            .setInterfaceId(HelloService.class.getName()) 
            .setRegistry(registryConfig)   
            .setInvokeType(RpcConstants.INVOKER_TYPE_FUTURE)
HelloService helloService = consumer.refer();
helloService.sayHello("xxx", 22);

String result = (String)SofaResponseFuture.getResponse(0,true);
```
通过 setInvokeType 指定调用方式为 future 方式，发起调用后通过 SofaResponseFuture.getResponse(0,true) 获得调用结果。第一个参数是获取结果的超时时间，第二个参数表示是否清除线程上下文中的结果。
SOFABoot 环境下使用方式如下：
```xml
<bean id="callback" class="xxx"/>
<sofa:reference id="sampleFacadeReferenceBolt" interface="com.alipay.sofa.rpc.bean.SampleFacade" local-first="false">
    <sofa:binding.bolt>
        <sofa:global-attrs type="callback" callback-ref="callback"/>
    </sofa:binding.bolt>
</sofa:reference>
```
通过 callback-ref 设置了回调类。回调类需要实现 com.alipay.sofa.rpc.core.invoke.SofaResponseCallback 。

## 直连调用
SOFARPC 支持指定地址进行调用的场景。使用方式如下，设置直连地址即可。
```java
ConsumerConfig<HelloService> consumer = new ConsumerConfig<HelloService>()        
            .setInterfaceId(HelloService.class.getName())        
            .setRegistry(registryConfig)        
            .setDirectUrl("bolt://127.0.0.1:12201");
```

## 调用方式

### 同步

### 异步

### 单向

### 回调

### 泛化

## 负载均衡
SOFARPC 提供多种负载均衡算法，目前支持以下五种：

| 类型              | 名称                 | 描述                                            |
|:-----------------|:--------------------|:-----------------------------------------------|
| random           | 随机算法             | 默认负载均衡算法。                                |
| localPref        | 本地优先算法          | 优先发现是否本机发布了该服务，如果没有再采用随机算法。 |
| roundRobin       | 轮询算法             | 方法级别的轮询，各个方法间各自轮询，互不影响。        |
| consistentHash   | 一致性hash算法       | 同样的方法级别的请求会路由到同样的节点。             |
| weightRoundRobin | 按权重负载均衡轮询算法 | 按照权重对节点进行轮询。性能较差，不推荐使用。        |

通过 ConsumerConfig 即可设置。
```java
ConsumerConfig consumerConfig = new ConsumerConfig();
consumerConfig.setLoadbalance("random");
```
## 自定义 Filter
SOFA-RPC 提供了一套良好的可扩展性机制，为各个模块提供 SPI 的能力。 SOFA-RPC 对请求与响应的过滤链处理方式是通过多个过滤器 Filter 来进行具体的拦截处理，该部分可由用户自定义 Filter 扩展，自定义 Filter 的执行顺序在内置 Filter 之后。具体方式如下：

1. 新建自定义 Filter 。
```java
public class CustomFilter extends Filter {    
    @Override    
    public boolean needToLoad(FilterInvoker invoker) {        
        return true;    
    }    
    @Override    
    public SofaResponse invoke(FilterInvoker invoker, SofaRequest request) throws SofaRpcException {        
        SofaResponse response = invoker.invoke(request);        
        return response;    
    }
}
```
2. 生效该自定义 Filter 到拦截器链中。这一步具体方式有三种。
  方式1：API方式。该种方式能够生效到指定的 provider 或 consumer 。
```java
// 服务提供者
providerConfig.setFilterRef(Arrays.asList(new CustomFilter()));
// 服务调用者
consumerConfig.setFilterRef(Arrays.asList(new CustomFilter()));
```
  方式2：在类上加上 @Extension 注解+配置扩展文件方式。
```java
@Extension("customer")
public class CustomFilter extends Filter {    
    @Override    
    public boolean needToLoad(FilterInvoker invoker) {        
        return true;    
    }    
    @Override    
    public SofaResponse invoke(FilterInvoker invoker, SofaRequest request) throws SofaRpcException {        
        SofaResponse response = invoker.invoke(request);        
        return response;    
    }
}
```
新建扩展文件 META-INF/services/sofa-rpc/com.alipay.sofa.rpc.filter.Filter 。内容如下：
```
customer=com.alipay.sofa.rpc.custom.CustomFilter
```
编码注入。
```java
// 服务提供者
providerConfig.setFilter(Arrays.asList("customer"));
// 服务调用者
consumerConfig.setFilter(Arrays.asList("customer"));
```
方式三：在类上加上 @Extension 注解+ @AutoActive 注解方式+配扩展文件方式。该种方式利用 @AutoActive 注解代替了上述第二中方式的编码注入步骤，能够生效于所有 provider 或 consumer 。其中 providerSide 参数表示是否生效于服务端， consumerSide 参数表示是否生效于服务端。
```java
@Extension("customer")
@AutoActive(providerSide = true, consumerSide = true)
public class customerFilter extends Filter {
		// ...
}
```
## 自定义 Router
SOFA-RPC 中对服务地址的选择也抽象为了一条处理链，由每一个 Router 进行处理。同 Filter 一样， SOFA-RPC 对 Router 提供了同样的扩展能力。
```java
@Extension(value = "customerRouter")
@AutoActive(consumerSide = true)
public class CustomerRouter extends Router {
   
    @Override
    public void init(ConsumerBootstrap consumerBootstrap) {
        
    }
    @Override
    public boolean needToLoad(ConsumerBootstrap consumerBootstrap) {
       return ture;
    }
    @Override
    public List<ProviderInfo> route(SofaRequest request, List<ProviderInfo> providerInfos) {
        return providerInfos;
    }
```
新建扩展文件 META-INF/services/sofa-rpc/com.alipay.sofa.rpc.client.Router 。内容如下：
```
customerRouter=com.alipay.sofa.rpc.custom.CustomRouter
```
如上自定义了一个 CustomerRouter ，生效于所有消费者。其中 init 参数 ConsumerBootstrap 是引用服务的包装类，能够拿到 ConsumerConfig ，代理类，服务地址池等对象。 needToLoad 表示是否生效该 Router ， route 方法即筛选地址的方法。
