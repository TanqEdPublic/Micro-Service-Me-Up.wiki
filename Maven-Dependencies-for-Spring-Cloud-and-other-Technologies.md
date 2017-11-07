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
