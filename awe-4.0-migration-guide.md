### Almis Web Engine - **[Home](home)**
---

# **AWE 4.0 Migration guide**

##  **Application Structure**

* Change project structure to a Spring Architecture:

> * **[application-name]** -> Project files (pom.xml, package.json...)
>   * src
>      * main
>          * **java** -> ApplicationBoot + Java classes
>          * **resources** -> Properties
>              * application/[application-name] -> XML files
>              * config -> AWE Properties overwritten
>              * js -> Javascript files
>              * css -> CSS files
>              * less -> LESS files
>              * schemas -> XSD Schemas
>              * static -> Images/Fonts
>              * webpack -> Webpack configuration
>              * sql -> SQL Initialization files
>      * test
>          * *java* -> JUnit Tests
>          * *resources* -> Test properties
>          * selenium -> Selenium suites

##  **Maven**

* Change POM file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <artifactId>[project-name]</artifactId>
  <packaging>war</packaging>

  <name>[Project name]</name>
  <description>[Project description]</description>

  <parent>
    <groupId>com.almis.awe</groupId>
    <artifactId>awe</artifactId>
    <version>4.0.1</version>
  </parent>

  <properties>
    <application.acronym>[project-acronym]</application.acronym>
    <spring.boot.version>1.5.1.RELEASE</spring.boot.version>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    <java.version>1.7</java.version>
    <awe.schemas>../../../static/schemas/awe</awe.schemas>
    <!-- Sonar properties -->
    <application.folder>.</application.folder>
    <sonar.sources>src</sonar.sources>
    <sonar.inclusions>src/main/java/**</sonar.inclusions>
    <sonar.jacoco.reportPath>target/jacoco.exec</sonar.jacoco.reportPath>
    <performancetest.host>localhost</performancetest.host>
    <performancetest.port>18080</performancetest.port>
    <performancetest.path></performancetest.path>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
      <exclusions>
        <exclusion>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
      </exclusions>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-activemq</artifactId>
    </dependency>
    <!-- logging -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-log4j2</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter</artifactId>
      <exclusions>
        <exclusion>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
      </exclusions>
    </dependency>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-web</artifactId>
      <version>2.8</version>
    </dependency>
    <dependency>
      <groupId>com.almis.awe</groupId>
      <artifactId>awe-controller</artifactId>
      <version>${project.version}</version>
    </dependency>
    <dependency>
      <groupId>com.almis.awe</groupId>
      <artifactId>awe-developer</artifactId>
      <version>${project.version}</version>
    </dependency>
    <!-- webjars -->
    <dependency>
      <groupId>org.webjars</groupId>
      <artifactId>webjars-locator</artifactId>
    </dependency>
    <dependency>
      <groupId>com.almis.awe</groupId>
      <artifactId>awe-client-angular</artifactId>
      <version>${project.version}</version>
    </dependency>
    <!-- Test -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.12</version>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-test</artifactId>
      <scope>test</scope>
    </dependency>
    <!-- https://mvnrepository.com/artifact/xmlunit/xmlunit -->
    <dependency>
      <groupId>xmlunit</groupId>
      <artifactId>xmlunit</artifactId>
      <version>1.5</version>
      <scope>test</scope>
    </dependency>

    <dependency>
      <groupId>org.seleniumhq.selenium</groupId>
      <artifactId>selenium-server</artifactId>
      <version>2.53.1</version>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>ant-contrib</groupId>
      <artifactId>ant-contrib</artifactId>
      <version>1.0b3</version>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-ldap</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-eureka</artifactId>
      <version>1.3.0.RELEASE</version>
    </dependency>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-feign</artifactId>
      <version>1.3.0.RELEASE</version>
      <exclusions>
        <exclusion>
          <groupId>io.reactivex</groupId>
          <artifactId>rxjava</artifactId>
        </exclusion>
      </exclusions>
    </dependency>
    <!-- JDBC Drivers -->
    <dependency>
      <groupId>com.oracle</groupId>
      <artifactId>ojdbc6</artifactId>
      <version>11.2.0.3</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>com.microsoft.sqlserver</groupId>
      <artifactId>sqljdbc4</artifactId>
      <version>RELEASE</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>com.sybase</groupId>
      <artifactId>jconn3</artifactId>
      <version>6.0</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.hsqldb</groupId>
      <artifactId>hsqldb</artifactId>
      <version>2.3.3</version>
      <scope>runtime</scope>
    </dependency>
  </dependencies>

  <!-- Profiles -->
  <profiles>
    <profile>
      <id>skipWar</id>
      <activation>
        <property>
          <name>skip.war</name>
          <value>true</value>
        </property>
      </activation>
      <build>
        <pluginManagement>
          <plugins>
            <plugin>
              <groupId>org.apache.maven.plugins</groupId>
              <artifactId>maven-resources-plugin</artifactId>
              <executions>
                <execution>
                  <phase>none</phase>
                </execution>
              </executions>
            </plugin>
            <plugin>
              <groupId>org.apache.maven.plugins</groupId>
              <artifactId>maven-dependency-plugin</artifactId>
              <executions>
                <execution>
                  <phase>none</phase>
                </execution>
              </executions>
            </plugin>
            <plugin>
              <groupId>org.springframework.boot</groupId>
              <artifactId>spring-boot-maven-plugin</artifactId>
              <executions>
                <execution>
                  <phase>none</phase>
                </execution>
              </executions>
            </plugin>
            <plugin>
              <groupId>org.apache.maven.plugins</groupId>
              <artifactId>maven-surefire-plugin</artifactId>
              <executions>
                <execution>
                  <phase>none</phase>
                </execution>
              </executions>
            </plugin>
            <plugin>
              <groupId>com.github.eirslett</groupId>
              <artifactId>frontend-maven-plugin</artifactId>
              <executions>
                <execution>
                  <phase>none</phase>
                </execution>
              </executions>
            </plugin>
            <plugin>
              <groupId>org.codehaus.mojo</groupId>
              <artifactId>xml-maven-plugin</artifactId>
              <version>1.0</version>
              <executions>
                <execution>
                  <phase>none</phase>
                </execution>
              </executions>
            </plugin>
          </plugins>
        </pluginManagement>
      </build>
    </profile>
  </profiles>

  <build>
    <finalName>[project-name]</finalName>
    <resources>
      <resource>
        <directory>src/main/resources</directory>
        <filtering>true</filtering>
      </resource>
    </resources>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <executions>
          <execution>
            <phase>prepare-package</phase>
            <id>unpack awe-generic-screens</id>
            <goals>
              <goal>unpack-dependencies</goal>
            </goals>
            <configuration>
              <includeGroupIds>com.almis.awe</includeGroupIds>
              <includeArtifactIds>awe-generic-screens</includeArtifactIds>
              <includes>schemas/**</includes>
              <outputDirectory>${project.build.directory}/classes/static/</outputDirectory>
            </configuration>
          </execution>
          <execution>
            <phase>prepare-package</phase>
            <id>unpack awe-client-angular</id>
            <goals>
              <goal>unpack-dependencies</goal>
            </goals>
            <configuration>
              <includeGroupIds>com.almis.awe</includeGroupIds>
              <includeArtifactIds>awe-client-angular</includeArtifactIds>
              <includes>images/**,fonts/**,js/**,css/**,less/**</includes>
              <outputDirectory>${project.build.directory}/classes/static/</outputDirectory>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <artifactId>maven-resources-plugin</artifactId>
        <version>3.0.2</version>
        <executions>
          <execution>
            <id>copy-resources</id>
            <phase>prepare-package</phase>
            <goals>
              <goal>copy-resources</goal>
            </goals>
            <configuration>
              <outputDirectory>${project.basedir}/src/main/resources/</outputDirectory>
              <resources>
                <resource>
                  <directory>${project.build.directory}/classes/static/</directory>
                  <includes>
                    <include>less/awe/variables.less</include>
                    <include>less/awe/mixins.less</include>
                  </includes>
                </resource>
                <resource>
                  <directory>${project.build.directory}/classes/static/</directory>
                  <includes>
                    <include>js/awe-tools/</include>
                  </includes>
                </resource>
              </resources>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
      <plugin>
        <groupId>com.github.eirslett</groupId>
        <artifactId>frontend-maven-plugin</artifactId>
        <version>0.0.27</version>
        <executions>
          <execution>
            <id>install node and npm</id>
            <goals>
              <goal>install-node-and-npm</goal>
            </goals>
            <configuration>
              <nodeVersion>v4.8.3</nodeVersion>
              <npmVersion>3.5.3</npmVersion>
            </configuration>
          </execution>
          <execution>
            <id>npm install</id>
            <goals>
              <goal>npm</goal>
            </goals>
            <configuration>
              <arguments>install</arguments>
            </configuration>
          </execution>
          <execution>
            <id>npm prune</id>
            <goals>
              <goal>npm</goal>
            </goals>
            <configuration>
              <arguments>prune</arguments>
            </configuration>
          </execution>
          <execution>
            <id>webpack</id>
            <goals>
              <goal>webpack</goal>
            </goals>
            <configuration>
              <arguments>--output-path "${project.build.directory}/classes/static/"</arguments>
            </configuration>
          </execution>
        </executions>
      </plugin>

      <!-- Validate XML files -->
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>xml-maven-plugin</artifactId>
        <version>1.0</version>
        <executions>
          <execution>
            <goals>
              <goal>validate</goal>
            </goals>
          </execution>
        </executions>
        <configuration>
          <validationSets>
            <validationSet>
              <dir>${project.build.directory}/classes/application/${application.acronym}/</dir>
              <validating>true</validating>
            </validationSet>
          </validationSets>
        </configuration>
      </plugin>

      <!-- Ant Plugin for launch selenium test -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-antrun-plugin</artifactId>
        <version>1.8</version>
        <executions>
          <execution>
            <!-- your Selenium tests should run in integration phase -->
            <phase>integration-test</phase>
            <configuration>
              <target if="launchSelenium">
                <ant antfile="build.xml" usenativebasedir="true" target="test-selenium" inheritall="true"
                     inheritrefs="true"/>
              </target>
            </configuration>
            <goals>
              <goal>run</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <!-- Build an executable JAR -->
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-jar-plugin</artifactId>
        <version>3.0.2</version>
        <configuration>
          <archive>
            <manifest>
              <addClasspath>true</addClasspath>
              <classpathPrefix>lib/</classpathPrefix>
              <mainClass>com.almis.awe.AweBootApplication</mainClass>
            </manifest>
          </archive>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

##  **Javascript & CSS generation**

* Define a webpack file to generate custom javascript and css

##  **XML files**

###  **Query & Maintain**

* Regular expressions
```
^(\s*<filter.*\s+)value(.*/>.*)$ => $1left-variable$2 -> Replace by left-variable and add the variable name
^(\s*<filter.*\s+)variable(.*/>.*)$ => $1right-variable$2
^(\s*<filter.*\s+)counterfield(.*/>.*)$ => $1right-field$2
^(\s*<filter.*\s+)countertable(.*/>.*)$ => $1right-table$2
^(\s*<filter.*\s+)field(.*/>.*)$ => $1left-field$2
^(\s*<filter.*\s+)table(.*/>.*)$ => $1left-table$2
```

* Direct replacement:
```
condition="=" => condition="eq"
condition="!=" => condition="ne"
condition="LIKE" => condition="like"
condition="NOT LIKE" => condition="not like"
condition="&gt;" => condition="gt"
condition="&gt;=" => condition="ge"
condition="&lt;" => condition="lt"
condition="&lt;=" => condition="le"
condition="IS NULL" => condition="is null"
condition="IS NOT NULL" => condition="is not null"
condition="IN" => condition="in"
condition="NOT IN" => condition="not in"
```

* Variable identifiers can't be used in field aliases.
* CASE and CONCAT definitions

###  **Services**

* Web services calls have been changed to microservices calls:

Examples:
```xml
  <service id="simpleGETMicroservice">
    <microservice name="alu-microservice" method="GET" endpoint="/invoke" />
  </service>
  
  <service id="simpleGETMicroservice2">
    <microservice name="alu-microservice2" method="GET" endpoint="/invoke" />
  </service>
  
  <service id="simpleGETMicroserviceWithWrapper">
    <microservice name="alu-microservice" method="GET" endpoint="/invoke" wrapper="com.almis.awe.service.dto.ServiceDataWrapper" />
  </service>
  
  <service id="simpleGETMicroserviceWithParameter">
    <microservice name="alu-microservice" method="GET" endpoint="/invoke">
      <service-parameter name="param1" type="STRING"/>
    </microservice>
  </service>
  
  <service id="simpleGETMicroserviceWithWildcard">
    <microservice name="alu-microservice" method="GET" endpoint="/invoke/{param1}">
      <service-parameter name="param1" type="STRING"/>
    </microservice>
  </service>
  
  <service id="simpleGETMicroserviceWithWildcardAndParameter">
    <microservice name="alu-microservice" method="GET" endpoint="/invoke/{param1}">
      <service-parameter name="param1" type="STRING"/>
      <service-parameter name="param2" type="STRING"/>
    </microservice>
  </service>
  
  <service id="simplePOSTMicroserviceWithParameters">
    <microservice name="alu-microservice" method="POST" endpoint="/invoke">
      <service-parameter name="param1" type="STRING"/>
      <service-parameter name="param2" type="STRING"/>
    </microservice>
  </service>
  
  <service id="simplePUTMicroserviceWithParameters">
    <microservice name="alu-microservice" method="PUT" endpoint="/invoke">
      <service-parameter name="param1" type="STRING"/>
      <service-parameter name="param2" type="STRING"/>
    </microservice>
  </service>
  
  <service id="simpleDELETEMicroserviceWithWildcard">
    <microservice name="alu-microservice" method="DELETE" endpoint="/invoke/{param1}">
      <service-parameter name="param1" type="STRING"/>
    </microservice>
  </service>
```

###  **Locales**

* Rename Local-XX.xml files to Locale-XX.xml
* Direct replacement:

```
<locals => <locales
</locals> => </locales>
<local => <locale
</local> => </locale>
```

###  **Screens**

* Direct replacement:

```
pagination="true" => managed-pagination="true"
```

##  **Java files**

### Java services must be migrated to Spring architecture

  * Add `@Service`
  * Extend from `ServiceConfig` class (it offers methods to access locales, properties, session and context parameters)
  * Use Spring methodology (`@Autowired`, `@Value`, etc)
* Adapt custom authentication if overwritten in application
* Class structure in AWE has been changed radically. Check your Java imports
* There are **two main packages** in **AWE 4.0**: awe-controller and awe-model. 
  * **awe-controller** is the **core package** of AWE. AWE based web applications must import this package.
     * To call AWE services, autowire services from `com.almis.awe.services` (No more Controller calls)
  * **awe-model** is the **interface package** of AWE. AWE related applications (communication modules, microservices, etc) can import this package to gain access to interface classes.
* Singletons (PropertySingleton, ElementSingleton, etc) are no more accesible. To work with properties, XML objects, etc extend your service from `ServiceConfig` class.
* `fill` client action now has only one parameter: `datalist`, which will contain the full DataList:

```java
serviceData.addClientAction(new ClientAction("fill")
   .setAddress(address)
   .addParameter("datalist", new CellData(datalist))
   .setAsync(true);
```

### `FileData` bean has now a new implementation:

Use `FileUtil.fileDataToString` to generate a token:

``` java
public String fileDataToString(FileData fileData)
```

Use `FileUtil.stringToFileData` to retrieve a FileData bean from a token:

```java
public FileData stringToFileData(String fileStringEncoded)
```

> **Note:** FileUtil is an autowireable @Component

##  **Web services** :arrow_right_hook: **Microservices**

* Adapt web service interface as microservice