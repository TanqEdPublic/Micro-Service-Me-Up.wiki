# Known problems for deploying a _spring cloud (Netflix)_ project with Docker container:

### 1. Publish or expose port

Normal Docker deploying process:
* create a Dockerfile
* add Docker dependency and plugin
* build Docker image
* **run Docker image**

Generally, command _server.port = port_ in _application.properties_ specifies a specific port for a spring project when it running. but if the project deploying with Docker, docker configuration is important as well. In other words, Docker will ignore the port set of spring project. 
 
There are two options for setting port: `-p` & `-expose`

Docker run command:
```bash
$ docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

* This binds port 8080 of the container to port 80 on localhost of the host machine.
  ```bash
  $ docker run -p 80:8080 ~ ~
  ```
* This exposes port 80 of the container without publishing the port to the host system’s interfaces.
  ```bash
  $ docker run --expose 80 ~ ~
  ```
  _There is another way exposing a specific port: add **EXPOSE** command to Docker file_
  ```dockerfile
  ~ ~
  EXPOSE 80
  ~ ~
  ```
### 2. Deploying micro-services with Docker

* In spring cloud (Netflix) environment, every micro-service will connect to the discovery (eureka) server. The command in _application.yml_ like this:
  ```yml
  eureka:
    client:
      serviceUrl:
        defaultZone: http://EurekaServerURL:PORT/eureka/
  ```
  The command to run Docker image just as usual:
  ```bash
  $ docker run --name=NAME -p 8080:8080 -t IMAGE_NAME
  ```
* Deploying micro-services on cloud (take _AWS_ for example):
  
  * get `Public DNS (IPv4)` of EC2 instance from _Amazon_.

  * configure _application.yml_:

    ```yml
    eureka:
      client:
        serviceUrl:
          defaultZone: http://Public_DNS_(IPv4):PORT/eureka/
    ```
  * run images:

    ```bash
    sudo docker run -d --name NAME -e JAVA_TOOL_OPTIONS="-Dspring.profiles.active=aws -Deureka.instance.hostname=$HOSTNAME" --net="host" IMAGENAME
    ```

    If using Java config to set host:
    ```bash
    sudo docker run -d --name NAME -e JAVA_TOOL_OPTIONS="-Dspring.profiles.active=aws" --net="host" IMAGENAME
    ```

  The original document: [link](https://stackoverflow.com/questions/31779344/how-should-i-configure-spring-cloud-with-netflix-zuul-and-eureka-in-a-docker-con)
