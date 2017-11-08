# Maven Installation and Setup on AWS

* Maven Installation
  Adopted from: https://gist.github.com/sebsto/19b99f1fa1f32cae5d00#gistcomment-1340989
  ```
  sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-
  maven.repo
  sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
  sudo yum install -y apache-maven
  mvn --version
  ```

AWS Linux machines has Java 1.7.0-openjdk install by default. Our Maven project properties set to Java 1.8

* Installation and Set Up for Java 1.8.0-openjdk

  * List of revision numbers
  ```yum search java | grep openjdk```

  * We pick following versions from list
  ```
  yum install java-1.8.0-openjdk-headless.x86_64
  yum install java-1.8.0-openjdk-devel.x86_64
  ```
  * Run and pick java 1.8
  ```update-alternatives --config java```
  * Run and pick java 1.8
  ```update-alternatives --config javac```


# Maven Dependencies Soup

In this article we would like to talk about common issues we met during project development while using Maven 
as dependencies manager.

## Spring Cloud Netflix API dependencies

To get a quick set-up for the project on cloud, we used spring dependency bundles called spring-cloud-starter-parent that include dependencies for Netflix API, as well as Spring Boot starter itself.
Cloud starters are coming in various versions like:
* Brixton
* Dalston
* Camden

For more details on versions, visit [spring cloud](http://projects.spring.io/spring-cloud/)

The essence of potential problems with Spring Cloud lies in a question "What other technologies you plan to use in this particular project?". 
Each of Spring Cloud version available has it's own dependency build. Most of them depend on Spring 4.2.x, few on 4.3.x. 
This can cause a conflicts with newer technologies built for latest Spring releases.
For example, if we want to use Neo4j database repositories, we have to run application on Spring 4.3.x version, otherwise repository won't be instantiated. Note that Mongodb can rely on 4.2.x. 

## Installing Maven in Amazon EC2 Linux instance

https://gist.github.com/sebsto/19b99f1fa1f32cae5d00
