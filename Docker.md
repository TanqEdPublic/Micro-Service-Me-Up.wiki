# What is Docker?
Docker is the world’s leading software container platform. Developers use Docker to eliminate “works on my machine” problems when collaborating on code with co-workers. Operators use Docker to run and manage apps side-by-side in isolated containers to get better compute density. Enterprises use Docker to build agile software delivery pipelines to ship new features faster, more securely and with confidence for both Linux, Windows Server, and Linux-on-mainframe apps.

# Docker For Developers
Docker automates the repetitive tasks of setting up and configuring development environments so that developers can focus on what matters: building great software.

Developers using Docker don’t have to install and configure complex databases nor worry about switching between incompatible language toolchain versions. When an app is dockerized, that complexity is pushed into containers that are easily built, shared and run. Onboarding a co-worker to a new codebase no longer means hours spent installing software and explaining setup procedures. Code that ships with Dockerfiles is simpler to work on: Dependencies are pulled as neatly packaged Docker images and anyone with Docker and an editor installed can build and debug the app in minutes.

# Install Docker
1. for Desktops:
* [Mac](https://docs.docker.com/docker-for-mac/install/)
* [Windows](https://docs.docker.com/docker-for-windows/install/)

2. for Cloud Providers:
* [AWS](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html#install_docker)
  * Update the installed packages and package cache on your instance.
  ``` $ sudo yum update -y ```
  * Install the most recent Docker Community Edition package.
  ``` $ sudo yum install -y docker ```
  * Start the Docker service.
  ``` $ sudo service docker start ```

3. for Servers:
* [Ubuntu](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)
  * Update the apt package index.

    ``` $ sudo apt-get update ```
  * Install the latest version of Docker CE, or go to the next step to install a specific version. Any existing installation of Docker is replaced.
    
      ``` $ sudo apt-get install docker-ce ```
    * On production systems, you should install a specific version of Docker CE instead of always using the latest. This output is truncated. List the available versions.
    
    ``` $ apt-cache madison docker-ce ```

    Choose a specific version to install. To install a specific version, append the version string to the package name and separate them by an equals sign (=):

    ``` $ sudo apt-get install docker-ce=<VERSION> ```

  * Verify that Docker CE is installed correctly by running.

    ``` $ sudo docker --version ```

# Building Docker image with Maven

1. Containerize an existing project:
Docker has a simple Dockerfile file format that it uses to specify the "layers" of an image. So let’s create **src/main/docker** folder and create a Dockerfile in Spring Boot project:
```dockerfile
FROM frolvlad/alpine-oraclejdk8:slim
VOLUME /tmp
ADD demo-0.0.1-SNAPSHOT.jar app.jar
RUN sh -c 'touch /app.jar'
ENV JAVA_OPTS=""
ENTRYPOINT [ "sh", "-c", "java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -jar /app.jar" ]
```
**demo-0.0.1-SNAPSHOT.jar** can be founnd in the **target** folder, change the file name with your .jar file. you can also use IDE (Eclipse/Intellij etc.) to build a .jar file 

2. Add a new plugin to **pom.xml** :
```XML
<properties>
   <docker.image.prefix>ImageName</docker.image.prefix>
</properties>
<build>
    <plugins>
        <plugin>
            <groupId>com.spotify</groupId>
            <artifactId>docker-maven-plugin</artifactId>
            <version>0.4.11</version>
            <configuration>
                <imageName>${docker.image.prefix}/${project.artifactId}</imageName>
                <dockerDirectory>src/main/docker</dockerDirectory>
                <resources>
                    <resource>
                        <targetPath>/</targetPath>
                        <directory>${project.build.directory}</directory>
                        <include>${project.build.finalName}.jar</include>
                    </resource>
                </resources>
            </configuration>
        </plugin>
    </plugins>
</build>
```

3. Create Docker image

* cmd to the prohect folder
* run ``` $ mvn package -Dmaven.test.skip=true docker:build ```

**\*Note:** Make sure Maven is installed. [Maven install tutorial](https://maven.apache.org/install.html)

4. Run Docker image

``` docker run --name=ProjectName -p 8080:8080 -t ImageName ```

**Simple commands for Docker:**

* Show images

  ``` $ docker images ``` or ```  $ docker images -a ```

* Delete a image

  ``` $ docker rmi IMAGE_ID/NAME ```

* Show Containers

  ``` $ docker ps ``` or ```  $ docker ps -a ```

* Operate containers

  ``` $ docker start/stop/restart/rm CONTAINER_ID/NAME ```

* If you get permission denied error, use **sudo** to run the failed command as root.

  
