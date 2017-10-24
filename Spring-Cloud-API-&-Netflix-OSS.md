# Why using Spring Cloud API and Netflix OSS?

To achieve our goals in developing micro services distributed system, we decided to use Spring Cloud Netflix API.
Netflix provides solutions for common distributed systems problems, that are test proven by their own services.
Spring Cloud Netflix integrate Netflix OSS (Operation Support System) to use in Spring Boot applications, auto-configuring and adapting it to Spring environment. With all this technologies in place, it becomes easier to build large scale distributed systems with flexible components that can be added, changed or even removed without critically effecting the whole system. 

## Components from the Netflix shop

### Service Discovery (_Eureka_)

Imagine our distributed system has 20 micro services spread across the network.
In order for system to be as the whole, this services have to communicate with each other.
How would one service know about others on the network? Would each service have to keep 
a record of other services on the network? 
Netflix answers this question with Eureka Service Discovery API.
If a service has to become a part of a system, it has to subscribe to Eureka.
Eureka registers services into it's lookup table and allows other services to find it.
The idea is similar to how DNS works on World Wide Web. 

### Intelligent proxy routing (_Zuul_)

Zuul service is a gateway to our distributed system. All the requests from clients of the services 
initially coming here. Zuul than uses Eureka service discovery to find a path to a particular micro service
the request is related to. Why it is called intelligent routing? Zuul allows to filter heading of the requests, refine
it and create a custom headers to further requests to a micro service.

### Circuit Breaker (_Hystrix_)

### Client Side Load Balancing (_Ribbon_)

## How to use API

### Eureka Service Discovery

An embedded Eureka server can be created with declarative Java configuration by following this steps.

1. **Dependencies**

In our project, we use Maven dependency management system, so Eureka Spring application will use 'pom.xml' file 
to obtain specified dependencies from Maven repositories. 

Add the following to `pom.xml` dependencies section:

```XML
<dependency>
     <!-- Spring Cloud starter -->
     <groupId>org.springframework.cloud</groupId>
     <artifactId>spring-cloud-starter</artifactId>
</dependency>

<dependency>
    <!-- Eureka service registration -->
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-eureka-server</artifactId>
</dependency>
```
2. **Enabling Eureka**

To enable Eureka inside Spring Boot application, we need to add `@EnableEurekaServer` annotation to a main method class. 

```Java
@SpringBootApplication
@EnableEurekaServer
public class ServiceDiscoveryServer {
    public static void main(String[] args) {
        // Tell server to look for application.properties or application.yml
        System.setProperty("spring.config.name", "application");
        SpringApplication.run(ServiceDiscoveryServer.class, args);
    }
}
```

3. **Configuring Eureka and it's clients** 

We can configure Eureka inside `application.yml` configuration file located in resources directory.

*Basic Eureka Server config:*
```YAML
server:
    port: 8080 # or some other preferred port

Eureka:
    server: # properties related to server behavior 


    instance: # properties related to behavior of this particular Eureka instance

        leaseExpirationDurationInSeconds: 10 # indicates the time that eureka server waits since it received the last
                                             # heartbeat before it can remove this instance from its view.

    # this attributes are to subscribe Eureka Clients. Since Eureka is not a Client, don't subscribe it to itself.
    client:
        registerWithEureka: false
        fetchRegistry: false

```

To configure client that needs to subscribe to Eureka Server add the following to application.yml:

*Basic Client Server config*
```YAML
eureka:
    instance:
        prefer-ip-address: true # When the application registers with eureka, 
                                # it will use its IP Address rather than its hostname.
        leaseRenewalIntervalInSeconds: 5   # How often client send heartbeats to Eureka server
    client:
        serviceUrl:
            # It is possible to configure service urls so that client uses closest zone of availability
            # Check for references: https://github.com/spring-cloud/spring-cloud-netflix/issues/1327
            defaultZone: http://localhost:8080/eureka/ # address of an Eureka Server

```

### Zuul Proxy Server

Zuul Server can be created using Java Spring Boot framework, just like an Eureka.

1. *Dependencies*

Add following dependencies to your Spring Boot project's `pom.xml`:
```XML
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-zuul</artifactId>
</dependency>

<dependency> 
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-eureka</artifactId>
</dependency>
```

2. *Enabling Zuul*

Enabling Zuul Proxy Server in your Boot project entry file:

```Java
@SpringBootApplication
@EnableDiscoveryClient
@EnableZuulProxy
public class ZuulProxyServiceApplication {

	public static void main(String[] args) {
                System.setProperty("spring.config.name", "application");
		SpringApplication.run(ZuulProxyServiceApplication.class, args);
	}
}
```

3. *Configuring Zuul*

We can configure Zuul using `properties.yml`.
What's need to be done is to subscribe Zuul to Eureka
and path definitions to other services Zuul proxying to.

*Basic Zuul config file would look something like this:*

```YML
# Name your application. Eureka will use this naming for discovery.
spring:
    application:
        name: gateway

# Subscribe with Eureka Server
eureka:
    instance:
        prefer-ip-address: true 
        leaseRenewalIntervalInSeconds: 5  

    client: 
        serviceUrl:
             defaultZone: http://localhost:8080/eureka

# Zuul configurations
zuul:
    routes:
        demo1: # 
            path: /demo1/** # paths that are exposed for Zuul to proxy to
            serviceId: DEMO1 # name of an Eureka aware service 
        dome2: 
            path: /demo2/**
            serviceId: DEMO2
```

4. *Customizing Zuul filters*
