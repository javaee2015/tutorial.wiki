When you develop web application, in order to fast develop we usually use **spring boot**
But when deploying server such as tomcat server, we have to exclude tomcat embedded from war package.

Maven pom.xml
1. Make sure package is set `<packaging>war</packaging>`
1. Make sure **exclude tag** is included 

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <exclusion>
                    <artifactId>spring-boot-starter-tomcat</artifactId>
                    <groupId>org.springframework.boot</groupId>
                </exclusion>
            </exclusions>
        </dependency>

**Other ways**: (not try)
add `<scope>provided</scope> to dependency
provided: require JDK will provide this dependecy.