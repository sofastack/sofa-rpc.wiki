#《用户手册》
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
  RegistryConfig表示注册中心。如上声明了服务注册中心的地址和端口是127.0.0.1:2181，协议是Zookeeper。

  2.ServerConfig
```java
 ServerConfig serverConfig = new ServerConfig()
            .setPort(8803)
            .setProtocol("bolt");
```

 ServerConfig表示服务运行容器。如上声明了一个使用8803端口和bolt协议的server。
 3.ProviderConfig
```java
ProviderConfig<HelloWorldService> providerConfig = new ProviderConfig<HelloWorldService>()
            .setInterfaceId(HelloWorldService.class.getName())    
            .setRef(new HelloWorldServiceImpl())    
            .setServer(serverConfig)  
            .setRegistry(registryConfig);
providerConfig.export();
```
 ProviderConfig表示服务发布。如上声明了服务的接口，实现和该服务运行的server。
 最终通过export()方法将这个服务发布出去了。
### 服务引用
服务引用涉及到两个类，`RegistryConfig` 和 `ConsumerConfig`。
```java
ConsumerConfig<HelloService> consumerConfig = new ConsumerConfig<HelloService>()
            .setInterfaceId(HelloService.class.getName())       
            .setRegistry(registryConfig);
HelloService helloService = consumerConfig.refer();
```
 ConsumerConfig表示服务引用，如上声明了所引用服务的接口和服务注册中心。
 最终通过refer()方法将这个服务引用，获取到该服务的远程调用的代理。
## SOFABoot-Starter
### XML
在xml方式中发布和引用服务的方式如下。sofa:service元素表示发布服务，sofa:reference元素表示引用服务。sofa:binding表示服务发布或引用的协议。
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
如下构建多个ServerConfig设置给ProviderConfig。在SOFABoot环境中配置多个binding即可。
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
如下构建多个多个RegistryConfig设置给ProviderConfig。
```java
List<RegistryConfig> registryConfigs = new ArrayList<RegistryConfig>();
registryConfigs.add(registryA);
registryConfigs.add(registryB);

providerConfig.setRegistry(registryConfigs);
```
* 参数设置。
API方式中，使用相应的对象set方法即可为其设置参数。特别说明的是SOFARPC提供了MethodConfig进行方法级别的参数设置，如下。
```java
MethodConfig methodConfigA = new MethodConfig();
MethodConfig methodConfigB = new MethodConfig();

List<MethodConfig> methodConfigs = new ArrayList<MethodConfig>();
methodConfigs.add(methodConfigA);
methodConfigs.add(methodConfigB);
        
providerConfig.setMethods(methodConfigs);
```
在SOFABoot环境中如下设置。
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

服务发布如上编程界面所示，参数和注册中心设置等同服务发布类似。需要注意的是一个服务引用只能使用一种协议。服务引用提供了多种调用方式。

| 调用方式 | 类型 | 说明 | 
| - | :-: | -: | 
| sync | 同步| 默认调用方式。| 
| future | 异步 | 调用后，消费方马上返回，当消费方需要结果的时候，需要消费方主动去获取数据。 | 
| callback | 异步 | 消费方提供一个回调接口，当提供方返回后，SOFA-RPC会执行回调接口。 |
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
通过setInvokeType指定调用方式为future方式，发起调用后通过SofaResponseFuture.getResponse(0,true)获得调用结果。第一个参数是获取结果的超时时间，第二个参数表示是否清除线程上下文中的结果。
SOFABoot环境下使用方式如下。
```xml
<bean id="callback" class="xxx"/>
<sofa:reference id="sampleFacadeReferenceBolt" interface="com.alipay.sofa.rpc.bean.SampleFacade" local-first="false">
        <sofa:binding.bolt>
            <sofa:global-attrs type="callback" callback-ref="callback"/>
        </sofa:binding.bolt>
</sofa:reference>
```
通过callback-ref设置了回调类。回调类需要实现com.alipay.sofa.rpc.core.invoke.SofaResponseCallback。
## 直连调用
SOFARPC支持指定地址进行调用的场景。使用方式如下，设置直连地址即可。
```java
ConsumerConfig<HelloService> consumer = new ConsumerConfig<HelloService>()        
            .setInterfaceId(HelloService.class.getName())        
            .setRegistry(registryConfig)        
            .setDirectUrl("bolt://" + 127.0.0.1 + ":12201");

```
## 负载均衡
SOFARPC提供多种负载均衡算法，目前支持以下五种。
| 类型 | 名称 | 描述 | 
| - | :-: | -: | 
| random | 随机算法| 默认负载均衡算法。| 
| localPref | 本地优先算法| 优先发现是否本机发布了该服务，如果没有再采用随机算法。 | 
| roundRobin | 轮询算法| 方法级别的轮询，各个方法间各自轮询，互不影响。 |
| consistentHash | 一致性hash算法 | 同样的方法级别的请求会路由到同样的节点。|
| weightRoundRobin | 按权重负载均衡轮询算法 | 按照权重对节点进行轮询。性能较差，不推荐使用。|
通过ConsumerConfig即可设置。
```java
ConsumerConfig consumerConfig = new ConsumerConfig();
consumerConfig.setLoadbalance("random");
```
## 自定义 Filter
SOFA-RPC提供了一套良好的可扩展性机制，为各个模块提供SPI的能力。SOFA-RPC对请求与响应的过滤链处理方式是通过多个过滤器Filter来进行具体的拦截处理，该部分可由用户自定义Filter扩展，自定义Filter的执行顺序在内置Filter之后。具体方式如下：
1. 新建自定义Filter。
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
2. 生效该自定义Filter到拦截器链中。这一步具体方式有三种。
    i.API方式。该种方式能够生效到指定的provider或consumer。
```java
// 服务提供者
providerConfig.setFilterRef(Arrays.asList(new CustomFilter()));
// 服务调用者
consumerConfig.setFilterRef(Arrays.asList(new CustomFilter()));
```
   ii.在类上加上@Extension注解+配置扩展文件方式。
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
  新建扩展文件META-INF/services/sofa-rpc/com.alipay.sofa.rpc.filter.Filter。内容如下：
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
   iii.在类上加上@Extension注解+@AutoActive注解方式+配扩展文件方式。该种方式利用
@AutoActive注解代替了上述第二中方式的编码注入步骤，能够生效于所有
provider或consumer。其中providerSide参数表示是否生效于服务端，consumerSide参数表示是否生效于服务端。
```java
@Extension("customer")
@AutoActive(providerSide = true, consumerSide = true)
public class customerFilter extends Filter {
		// ...
}
```
## 自定义 Router
SOFA-RPC中对服务地址的选择也抽象为了一条处理链，由每一个Router进行处理。同Filter一样，SOFA-RPC对Router提供了同样的扩展能力。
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
新建扩展文件META-INF/services/sofa-rpc/com.alipay.sofa.rpc.client.Router。内容如下：
```
customerRouter=com.alipay.sofa.rpc.custom.CustomRouter
```
如上自定义了一个CustomerRouter，生效于所有消费者。其中init参数ConsumerBootstrap是引用服务的包装类，能够拿到ConsumerConfig，代理类，服务地址池等对象。needToLoad表示是否生效该Router，route方法即筛选地址的方法。
## 链路数据透传
链路数据透传功能支持应用向调用上下文中存放数据，达到整个链路上的应用都可以操作该数据。
使用方式如下，可分别向链路的request和response中放入数据进行透传，并可获取到链路中相应的数据。
```java
RpcInvokeContext.getContext().putRequestBaggage("key_request","value_request");
RpcInvokeContext.getContext().putResponseBaggage("key_response","value_response");

RpcInvokeContext.getContext().getAllRequestBaggage("key_request");
RpcInvokeContext.getContext().getAllRequestBaggage("key_response");
```
## 预热转发
   该功能提供服务端机器将接收到的流量转发给同集群内其它机器的能力。该功能常被用于集群内少数机器的启动场景。服务端处于刚刚启动完成的时间段内，此时如果有大量流量进入导致在短时间触发多次FULL GC，CPU 暴涨。因此可以利用服务端流量转发的功能在短时间内进行预热，然后再接收正常的流量比重。
该功能使用方式如下。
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
如上，该应用的预热期为120s,在预期热内会将70%的流量转发到集群中其它机器上，在预热完成后会将20%的流量转发到127.0.0.1地址上。
在 SOFABoot 环境中使用预热转发就很简单了，不再需要进行SOFA-RPC的一系列API调用，直接在application.properties中配置即可。
```java
core_proxy_url=weightStarting:0.7,during:120,weightStarted:0.2,address:127.0.0.1,uniqueId:core_unique
core_unique=AAA
```
这里需要注意的是第一个配置中的uniqueId:core_unique，SOFABoot 在加载配置时，会以core_unique作为key再从配置中读取对应的value，也就是说，第二个配置中的AAA才是真正的uniqueId值。
## 预热权重
预热权重功能让客户端机器能够根据服务端的相应权重进行流量的分发。该功能也常被用于集群内少数机器的启动场景。利用流量权重功能在短时间内对服务端机器进行预热，然后再接收正常的流量比重。
运行机制如下：
1.服务端服务在启动时会将自身的预热时间，预热期内权重，预热完成后的正常权重推送给服务注册中心。如上图ServiceB指向Service Registry。
2.客户端在引用服务的时候会获得每个服务实例的预热权重信息。如上图Service Registry指向client。
3.客户端在进行调用的时候会根据服务所在地址的预热时期所对应的权重进行流量分发。如上图client指向ServiceA和ServiceB。ServiceA预热完毕，权重默认100，ServiceB处于预热期，权重为10，因此所承受流量分别为100%110和10&110。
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

