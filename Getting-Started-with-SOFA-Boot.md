# SOFABoot环境下使用SOFARPC

## 创建工程
1. 环境准备。SOFABoot 需要 JDK7 或者 JDK8 ，需要采用 Apache Maven 2.2.5 或者以上的版本来编译。
2. 工程构建。SOFABoot 构建在Spring Boot之上。因此可以使用[Spring Boot 的工程生成工具 ](http://start.spring.io/)来生成一个标准的Spring Boot工程。
3. 引入 SOFABoot 环境。生成的Spring Boot标准工程直接使用的 Spring Boot 的parent依赖，改为 SOFABoot 提供的parent依赖，该parent提供并管控了多种SOFABoot提供的starter。
```
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>${spring.boot.version}</version>
	<relativePath/> 
</parent>
```
  替换为：
```
<parent>
    <groupId>com.alipay.sofa</groupId>
    <artifactId>sofaboot-dependencies</artifactId>
    <version>2.3.0</version>
</parent>
```
4. 引入RPC Starter。
```
<dependency>
     <groupId>com.alipay.sofa</groupId>
     <artifactId>rpc-sofa-boot-starter</artifactId>
 </dependency>
```
5. 声明 SOFABoot 的xsd文件
  在要使用的XML配置文件中将头部xsd文件的声明设置为如下。这样就能够使用 SOFABoot 定义的XML元素进行开发。
```java
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:sofa="http://sofastack.io/schema/sofaboot"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
            http://sofastack.io/schema/sofaboot   http://sofastack.io/schema/sofaboot.xsd"
       default-autowire="byName">
```

## 定义服务接口与实现
  其中rest注解是为了发布成rest服务。
```java
@Path("/webapi/rest/person")
@Consumes("application/json;charset=UTF-8")
@Produces("application/json;charset=UTF-8")
public interface PersonService {

    @GET
    @Path("/sayName/{string}")
    String sayName(@PathParam("string") String string);

}

public class PersonServiceImpl implements PersonService {

    @Override
    public String sayName(String string) {
        return "hi " + string + "!";
    }
}
```
## 服务端发布服务
  在xml文件中编写如下配置。Spring上下文在刷新时，SOFABoot 就将该服务实现注册到了服务器上，以bolt协议与客户端进行通信地址，并将地址等元数据发布到了注册中心(这里默认使用的本地文件作为注册中心)。
```java
<bean id="personServiceImpl" class="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonServiceImpl"/>

<sofa:service ref="personServiceImpl" interface="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonService">
     <sofa:binding.bolt/>
</sofa:service>
```
## 客户端引用服务
  在xml文件中编写如下配置。Spring上下文刷新时，SOFABoot 会生成一个RPC的代理bean，即personReferenceBolt。这样就可以直接在代码中使用该bean进行远程调用了。
 这里要特别说明的是在该配置中你看到了一个服务级别的属性local-first=false。该属性会使得当前服务在发起调用时，不会优先调用本地发布的服务。默认为true。因为该示例工程发布服务和引用服务都是在同一jvm上，因此这里将该属性设为false以发起网络调用。
```
<sofa:reference id="personReferenceBolt" interface="com.alipay.sofa.boot.examples.demo.rpc.bean.PersonService" local-first="false">
     <sofa:binding.bolt/>
</sofa:reference>
```
## 运行
  在SpringBoot的启动类中编码如下。其中利用ImportResource将上述的xml文件加载。
```java

@SpringBootApplication
@ImportResource({ "classpath*:rpc-starter-example.xml" })
public class SofaBootRpcDemoApplication {

      ApplicationContext applicationContext = SpringApplication.run(SofaBootRpcDemoApplication.class, args);

      PersonService personBolt = (PersonService) applicationContext.getBean("personReferenceBolt");

      System.out.println(personBolt.sayName("bolt"));
    

}
```
  打印结果如下：
```
hi bolt!
```
以上就完成了一次服务发布和服务应用。