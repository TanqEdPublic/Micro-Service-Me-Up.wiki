# Known problems for deploying a _spring cloud (Netflix)_ project with AWS EC2 instance:

One AWS EC2 instance has a public Ip and a private Ip address:

*  A public IP address is an IPv4 address that's reachable from the Internet. You can use public addresses for communication between your instances and the Internet.

* A private IPv4 address is an IP address that's not reachable over the Internet. You can use private IPv4 addresses for communication between instances in the same network (EC2-Classic or a VPC).

We deploy Eureka Server & Client Services on AWS to build the cloud structure. Generally, Eureka Server discovered these services and provide communication ways (HostName/IpAddress).  

By default, Eureka Server gets Client Services' private Ip. Then, a problem comes out:

One Services can connect to others **only** when all Services sets up on one EC2 instance or instances of one account.

To solve this problem, we need changing the private Ip to public Ip. The solution as follows:

In your Client Service project, creating a config class like this:

```java
@Configuration
@EnableAsync
@Import(InetUtils.class)
public class EmailConfiguration {
    @Value("${server.port}")     // get port from yml/properties file
    private int port;

    @Bean
    @Autowired
    public EurekaInstanceConfigBean eurekaInstanceConfig(InetUtils inetUtils) {
        EurekaInstanceConfigBean config = new EurekaInstanceConfigBean(inetUtils);
        AmazonInfo info = AmazonInfo.Builder.newBuilder().autoBuild("eureka");
        config.setHostname(info.get(AmazonInfo.MetaDataKey.publicHostname));
        config.setIpAddress(info.get(AmazonInfo.MetaDataKey.publicIpv4));
        config.setNonSecurePort(port);
        config.setDataCenterInfo(info);
        return config;
    }
}
```
Then, dockerize the project...

Note: the command for Image running should change to this:

```bash
$ sudo docker run -d --name NAME -e JAVA_TOOL_OPTIONS="-Dspring.profiles.active=aws" --net="host" IMAGENAME
```

The original solution on web: [link](https://github.com/spring-cloud/spring-cloud-netflix/issues/432#issuecomment-135327850)


