
#  编程界面

## API
### 服务发布
  服务发布过程涉及到三个类 `RegistryConfig` ，`ServerConfig` ，`ProviderConfig` 。

1. RegistryConfig
```java
RegistryConfig registryConfig = new RegistryConfig()
            .setProtocol("zookeeper")
            .setAddress("127.0.0.1:2181")
```
RegistryConfig 表示注册中心。如上声明了服务注册中心的地址和端口是127.0.0.1:2181，协议是 Zookeeper 。

2. ServerConfig
```java
ServerConfig serverConfig = new ServerConfig()
            .setPort(8803)
            .setProtocol("bolt");
```
ServerConfig 表示服务运行容器。如上声明了一个使用8803端口和 bolt 协议的 server 。

3. ProviderConfig
```java
ProviderConfig<HelloWorldService> providerConfig = new ProviderConfig<HelloWorldService>()
            .setInterfaceId(HelloWorldService.class.getName())    
            .setRef(new HelloWorldServiceImpl())    
            .setServer(serverConfig)  
            .setRegistry(registryConfig);
providerConfig.export();
```
ProviderConfig 表示服务发布。如上声明了服务的接口，实现和该服务运行的 server 。
最终通过 export 方法将这个服务发布出去了。

### 服务引用
服务引用涉及到两个类， `RegistryConfig` 和 `ConsumerConfig` 。
```java
ConsumerConfig<HelloService> consumerConfig = new ConsumerConfig<HelloService>()
            .setInterfaceId(HelloService.class.getName())       
            .setRegistry(registryConfig);
HelloService helloService = consumerConfig.refer();
```
ConsumerConfig 表示服务引用，如上声明了所引用服务的接口和服务注册中心。
最终通过 refer 方法将这个服务引用，获取到该服务的远程调用的代理。

## SOFABoot-Starter

### XML
在xml方式中发布和引用服务的方式如下。 sofa:service 元素表示发布服务， sofa:reference 元素表示引用服务。 sofa:binding 表示服务发布或引用的协议。
```xml
<bean id="personServiceImpl" class="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonServiceImpl"/>
<sofa:service ref="personServiceImpl" interface="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonService">
    <sofa:binding.bolt/>
</sofa:service>
```
```xml
<sofa:reference id="personReferenceBolt" interface="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonService">
     <sofa:binding.bolt/>
</sofa:reference>
```
### Annotation 
注解方式的编程界面会在后续版本开发，如果你能参与贡献就更好了。

# 功能特性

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

* 参数设置。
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

| 调用方式 | 类型 | 说明 | 
| - | :-: | -: | 
| sync | 同步| 默认调用方式。| 
| future | 异步 | 调用后，消费方马上返回，当消费方需要结果的时候，需要消费方主动去获取数据。 | 
| callback | 异步 | 消费方提供一个回调接口，当提供方返回后， SOFA-RPC 会执行回调接口。 |
| oneway | 异步 | 消费方发送请求后，直接返回，忽略提供方的处理结果。|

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
            .setDirectUrl("bolt://" + 127.0.0.1 + ":12201");
```

## 负载均衡
SOFARPC 提供多种负载均衡算法，目前支持以下五种：

| 类型 | 名称 | 描述 | 
| - | :-: | -: | 
| random | 随机算法| 默认负载均衡算法。| 
| localPref | 本地优先算法| 优先发现是否本机发布了该服务，如果没有再采用随机算法。 | 
| roundRobin | 轮询算法| 方法级别的轮询，各个方法间各自轮询，互不影响。 |
| consistentHash | 一致性hash算法 | 同样的方法级别的请求会路由到同样的节点。|
| weightRoundRobin | 按权重负载均衡轮询算法 | 按照权重对节点进行轮询。性能较差，不推荐使用。|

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
    i.API方式。该种方式能够生效到指定的 provider 或 consumer 。
```java
// 服务提供者
providerConfig.setFilterRef(Arrays.asList(new CustomFilter()));
// 服务调用者
consumerConfig.setFilterRef(Arrays.asList(new CustomFilter()));
```
    ii.在类上加上 @Extension 注解+配置扩展文件方式。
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
    iii.在类上加上 @Extension 注解+ @AutoActive 注解方式+配扩展文件方式。该种方式利用 @AutoActive 注解代替了上述第二中方式的编码注入步骤，能够生效于所有 provider 或 consumer 。其中 providerSide 参数表示是否生效于服务端， consumerSide 参数表示是否生效于服务端。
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

## 链路数据透传
链路数据透传功能支持应用向调用上下文中存放数据，达到整个链路上的应用都可以操作该数据。
使用方式如下，可分别向链路的 request 和 response 中放入数据进行透传，并可获取到链路中相应的数据。
```java
RpcInvokeContext.getContext().putRequestBaggage("key_request","value_request");
RpcInvokeContext.getContext().putResponseBaggage("key_response","value_response");

RpcInvokeContext.getContext().getAllRequestBaggage("key_request");
RpcInvokeContext.getContext().getAllRequestBaggage("key_response");
```

## 预热转发
该功能提供服务端机器将接收到的流量转发给同集群内其它机器的能力。该功能常被用于集群内少数机器的启动场景。服务端处于刚刚启动完成的时间段内，此时如果有大量流量进入导致在短时间触发多次 FULL GC ， CPU 暴涨。因此可以利用服务端流量转发的功能在短时间内进行预热，然后再接收正常的流量比重。
该功能使用方式如下:

1.创建转发器。
```java
IpTransmitLauncher transmitLauncher = (IpTransmitLauncher) TransmitLauncherFactory.getTransmitLauncher("ip");
```

2.定义转发所使用的服务注册中心，并设置给转发器。
```java
RegistryConfig registryConfig = new RegistryConfig()
            .setProtocol("zookeeper")    
            .setAddress("11.166.1.35:2181");
ipTransmitLauncher.setRegistry(transmitRegistry);
```

3.解析转发方式的配置，并加载给转发器。
```java
String rule = "weightStarting:1,during:2,weightStarted:0,address:127.0.0.1,uniqueId:core_unique";
TransmitConfig config = TransmitConfigHelper.parseTransmitConfig(appName, rule);
ipTransmitLauncher.load(appName, config);
```

4.开启流量转发。
```java
ipTransmitLauncher.startTransmit(appName);
```

其中转发方式的配置分为两种：

1.所有流量都转发到该地址。
```
core_proxy_url=127.0.0.1
```

2.按照指定比例和指定预热期进行流量的转发。
```
weightStarting:0.7,during:120,weightStarted:0.2,address:127.0.0.1
```

如上，该应用的预热期为 120s ,在预期热内会将70%的流量转发到集群中其它机器上，在预热完成后会将 20% 的流量转发到 127.0.0.1 地址上。
在 SOFABoot 环境中使用预热转发就很简单了，不再需要进行 SOFA-RPC 的一系列 API 调用，直接在 application.properties 中配置即可。
```
core_proxy_url=weightStarting:0.7,during:120,weightStarted:0.2,address:127.0.0.1,uniqueId:core_unique
core_unique=AAA
```
这里需要注意的是第一个配置中的uniqueId:core_unique，SOFABoot 在加载配置时，会以core_unique作为key再从配置中读取对应的value，也就是说，第二个配置中的AAA才是真正的uniqueId值。

## 预热权重
预热权重功能让客户端机器能够根据服务端的相应权重进行流量的分发。该功能也常被用于集群内少数机器的启动场景。利用流量权重功能在短时间内对服务端机器进行预热，然后再接收正常的流量比重。
运行机制如下：
1.服务端服务在启动时会将自身的预热时间，预热期内权重，预热完成后的正常权重推送给服务注册中心。如上图 ServiceB 指向 Service Registry 。
2.客户端在引用服务的时候会获得每个服务实例的预热权重信息。如上图 Service Registry 指向 client 。
3.客户端在进行调用的时候会根据服务所在地址的预热时期所对应的权重进行流量分发。如上图 client 指向 ServiceA 和 ServiceB 。 ServiceA 预热完毕，权重默认 100 ， ServiceB 处于预热期，权重为 10，因此所承受流量分别为 100%110 和 10%110 。
该功能使用方式如下。
```java
ProviderConfig<HelloWordService> providerConfig = new ProviderConfig<HelloWordService>() 
            .setWeight(100) 
            .setParameter(ProviderInfoAttrs.ATTR_WARMUP_WEIGHT,"10") 
            .setParameter(ProviderInfoAttrs.ATTR_WARM_UP_END_TIME,"12000");
```
如上，该服务的预热期为12s，在预热期内权重为10，预热期结束后的正常权重为100。如果该服务一共发布在两个机器A,B上，A机器正处于预热期内，并使用上述配置，B已经完成预热，正常权重为200。那么客户端在调用的时候，此时流量分发的比重为10：200，A机器预热结束后，流量分发比重为100：200。
在SOFABoot中，如下配置预热时间，预热期间权重和预热完后的权重即可。
```java
<sofa:reference id="sampleRestFacadeReferenceBolt" interface="com.alipay.sofa.endpoint.facade.SampleFacade">
    <sofa:binding.bolt>
         <sofa:global-attrs weight="100" warm-up-time="10000" warm-up-weight="1000"/>
     </sofa:binding.bolt>
</sofa:reference>
```
## 自动故障剔除
   集群中通常一个服务有多个服务提供者。其中部分服务提供者可能由于网络，配置，长时间fullgc，线程池满，硬件故障等导致长连接还存活但是程序已经无法正常响应。单机故障剔除功能会将这部分异常的服务提供者进行降级，使得客户端的请求更多地指向健康节点。当异常节点的表现正常后，单机故障剔除功能会对该节点进行恢复，使得客户端请求逐渐将流量分发到该节点。单机故障剔除功能解决了服务故障持续影响业务的问题，避免了雪崩效应。可以减少人工干预需要的较长的响应时间，提高系统可用率。
   运行机制：单机故障剔除会统计一个时间窗口内的调用次数和异常次数，并计算每个服务对应ip的异常率和该服务的平均异常率，当达到ip异常率大于服务平均异常率到一定比例时，会对该服务+ip的维度进行权重降级。如果该服务+ip维度的权重并没有降为0，那么当该服务+ip维度的调用情况正常时，则会对其进行权重恢复。整个计算和调控过程异步进行，不会阻塞调用。
单机故障剔除的使用方式如下：
```java
FaultToleranceConfig faultToleranceConfig = new FaultToleranceConfig();
        faultToleranceConfig.setRegulationEffective(true);
        faultToleranceConfig.setDegradeEffective(true);
        faultToleranceConfig.setTimeWindow(20);
        faultToleranceConfig.setWeightDegradeRate(0.5);

FaultToleranceConfigManager.putAppConfig("appName", faultToleranceConfig);
```
如上，该应用会在打开了单机故障剔除开关，每20s的时间窗口进行一次异常情况的计算，如果某个服务+ip的调用维度被判定为故障节点，则会进行将该服务+ip的权重降级为0.5倍。

# 配置参考手册

## RegistryConfig
| 属性 | 名称 | 默认值 | 备注 | 
| - | :-: | :-: | :-:|
| protocol | 协议 | zookeeper | 目前支持zookeeper和local |
| address | 注册中心地址 | | 和index属性必选一个 |
| index | 指定注册中心寻址服务的地址 | | 和address属性必选一个 |
| register | 是否注册服务 | true |  |
| subscribe | 是否订阅服务 | true |  |
| timeout | 调用注册中心超时时间 | 10s |  |
| connectTimeout | 连接注册中心超时时间 | 20s |  |
| file | local协议时使用的本地文件位置 | $HOME |  |

## ServerConfig
| id | Id | 自动生成 | 备注 |
| - | :-: | :-: | :-:| 
| protocol | 协议 | bolt | 目前支持bolt，rest，dubbo | 
| host | 主机 | 0.0.0.0 |  | 
| port | 端口 | 12200 |  | 
| contextPath | 上下文路径 | / |  | 
| ioThreads | IO线程池数 | 0 | 取决于实现，可能不生效。例如bolt默认cpu*2。0表示自动计算。 | 
| threadPoolType | 业务线程池类型 | cached |  | 
| coreThreads | 业务线程池核心大小 | 80(override 20) |  | 
| maxThreads | 业务线程池最大值 | 400(override 200) |  | 
| telnet | 是否允许telnet | true | 取决于实现，可能不生效。例如bolt不支持telnet。 |
| queueType | 业务线程池类型 | normal | 另外还有优先级队列等 | 
| queues | 业务线程池队列 | 1000(override 0) |  | 
| aliveTime | 业务线程池存活时间 | 300000(override 60000) |  | 
| preStartCore | Id | 自动生成 |  | 
| accepts | 最大长连接数量 | 100000 | 取决于实现，可能不生效。 | 
| serialization | 序列化协议 | hesisan2 |  | 
| virtualHost | 虚拟主机地址 |  | 注册到注册中心时优先使用 | 
| virtualPort | 虚拟主机端口 |  | 注册到注册中心时优先使用 | 
| epoll | 使用 | false | 取决于实现，可能不生效。 | 
| daemon | 是否守护端口 | true | true的话随主线程退出而退出，false的话则要主动退出 | 
| adaptivePort | 是否调整端口 | false | 当端口被占用，自动+1进行适应 | 
| transport | 传输层实现 | bolt (cover netty4) | 取决于实现，可能不生效 | 
| autoStart | 是否自动启动端口 | true |  | 
| stopTimeout | 优雅关闭超时时间（毫秒） | 10000(override 20000) |  | 
| boundHost | 绑定的地址 | | 默认取host值。 | 
| parameters | 额外属性 | | Map<String, String> | 

## ProviderConfig
| 属性 | 名称 | 默认值 | 备注 |
| - | :-: | :-: | :-:|
| id | ID | 自动生成 |  | 
| application | 应用对象 | 空ApplicationConfig |  | 
| interfaceId | 服务接口（唯一标识元素） |  | 不管是普通调用和返回调用，这里都设置实际的接口类 |
| uniqueId | 服务标签（唯一标识元素） |  |  |
| version | 服务版本（唯一标识元素） |  |  | 
| filterRef | 过滤器配置实例 |  | List | 
| filter | 过滤器配置别名 |  | 多个用逗号隔开 | 
| registry | 服务端注册中心 |  | List | 
| methods | 方法级配置 |  | Map<String, MethodConfig> | 
| serialization | 序列化协议 | hessian2 |  | 
| register | 是否注册 | true | 取决于实现，可能不生效。 | 
| subscribe | 是否订阅 | true | 取决于实现，可能不生效。 | 
| proxy | 代理类型 | javassist | 还有JDK动态代理 | 
| group | 服务分组 |  |  | 
| ref | 服务接口实现类 |  |  | 
| server | 服务端 |  | List，可以一次发到多个服务端 | 
| delay | 服务延迟发布时间 |  | 服务延迟 | 
| weight | 服务静态权重 |  |  |
| include | 包含的方法 |  |  |
| exclude | 不包含的方法 |  |  |
| dynamic | 是否动态注册 |  |  | 
| priority | 服务优先级 |  |  | 
| bootstrap | 服务发布启动器 | bolt |  | 
| executor | 自定义线程池 |  |  | 
| timeout | 服务端执行超时时间 |  |  | 
| concurrents | 并发执行请求 |  | 接口下每方法的最大可并行执行请求数，配置-1关闭并发过滤器，等于0表示开启过滤但是不限制 | 
| cacheRef | 结果缓存实现类 |  |  | 
| mocakRef | Mock实现类 |  |  | 
| mock | 是否开启Mock |  |  |
| validation | 是否开启参数验证(jsr303) |  |  |  
| compress | 是否启动压缩 | false |  |  
| cache | 是否启用结果缓存 | false |  |
| parameters | 额外属性 | | Map<String, String> |    
  
## ConsumerConfig
| 属性 | 名称 | 默认值 | 备注 |
| - | :-: | :-: | :-:|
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
| onReturn | 并发执行请求数 | | 接口下每方法的最大可并行执行请求数，配置-1关闭并发过滤器，等于0表示开启过滤但是不限制 |
| cacheRef | 结果缓存实现类 | |  |
| mocakRef | Mock实现类 | |  |
| cache | 是否启用结果缓存 | false |  |
| mock | 是否开启Mock | |  |
| validation | 是否开启参数验证 | | 基于JSR303 |
| compress | 是否启动压缩 | false |  |
| parameters | 额外属性 | | Map<String, String> |

## MethodConfig
| 属性 | 名称 | 默认值 | 备注 |
| - | :-: | :-: | :-:|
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

## 预热转发
| 属性 | 描述 | 默认值 | 备注 |
| - | :-: | :-: | :-:|
| during | 预热时间 | 0 |  |
| weightStarting | 预热期转发比例 | 1 | RPC框架内部会在集群中随机 找一台机器以此权重转出 |
| weightStarted | 预热完成后转发比例 | 0 | 预热结束后将会一直生效 |
| address | 预热期过后的转发地址 | 空 | 预热后将会一直生效 |
| uniqueId | 同 appName 多集群部署的情况下，要区别不同集群可以通过配置此项区分。指定一个自定义的系统变量（例如机房、分组等），保证集群唯一即可。 |  | 注意该uniqueId并不是配置字符串中的uniqueid。在纯RPC环境中，需要手动设置到TransmitConfig中；在SOFABoot 环境中，配置字符串中的uniqueId作为key，SOFA Boot 会通过该key动态从配置文件中读取value作为uniqueid值设置到RPC中。 |

## 自动故障剔除
| 属性 | 描述 | 默认值 |
| - | :-: | :-: |
| timeWindow | 时间窗口大小：对统计信息计算的周期。 | 10s |
| leastWindowCount | 时间窗口内最少调用数：只有在时间窗口内达到了该最低值的数据才会被加入到计算和调控中。 | 10次 |
| leastWindowExceptionRateMultiple | 时间窗口内异常率与服务平均异常率的降级比值：在对统计信息进行计算的时候，会计算出该服务所有有效调用ip的平均异常率，如果某个ip的异常率大于等于了这个最低比值，则会被降级。 | 6倍 |
| weightDegradeRate | 降级比率：地址在进行权重降级时的降级比率。 | 1/20 |
| weightRecoverRate | 恢复比率：地址在进行权重恢复时的恢复比率。 | 2倍 |
| degradeEffective | 降级开关：如果应用打开了这个开关，则会对符合降级的地址进行降级，否则只会进行日志打印。 | false(关闭) |
| degradeLeastWeight | 降级最小权重：地址权重被降级后的值如果小于这个最小权重，则会以该最小权重作为降级后的值。 | 0 |
| degradeMaxIpCount | 降级的最大ip数：同一个服务被降级的ip数不能超过该值。 | 2 |
| regulationEffective | 全局开关：如果应用打开了这个开关，则会开启整个单点故障自动剔除摘除功能，否则完全不进入该功能的逻辑。 | false(关闭) |