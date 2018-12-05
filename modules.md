### Almis Web Engine - **[Configuration guide](configuration-guide)**
---

# **AWE Modules**
---

## Table of Contents

* **[Introduction](#introduction)**
* **[Rest module](#rest-module)**
* **[HSQL database module](#hsql-database-module)**
* **[Scheduler module](#scheduler-module)**
* **[File manager](#file-manager-module)**
* **[Sign up module](#sign-up-module)**

# **Introduction**

AWE has a number of modules or plugins available to integrate with different systems so that your application can use them to get new features. These modules are completely optional so that if the web application does not require them, needless to add to your `pom.xml`

# **Rest module**

This module allows use the queries and maintains defined in your application as rest services. This way you can invoke by api rest.

To use this module, the following steps are necessary:

- Add **awe rest dependencies** to pom.xml descriptor.

```xml
<dependencies>
...
  <!-- AWE rest -->
  <dependency>
    <groupId>com.almis.awe</groupId>
    <artifactId>awe-rest</artifactId>
    <version>${awe.version}</version>
  </dependency>
...
</dependencies>
```

Also, check if your `web.xml`file contains the next servlet:

```xml
...
  <servlet>
    <servlet-name>Rest</servlet-name>
    <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
    <init-param>
      <param-name>jersey.config.server.provider.packages</param-name>
      <param-value>com.almis.awe.rest</param-value>
    </init-param>
  </servlet>
  <servlet-mapping>
    <servlet-name>Rest</servlet-name>
    <url-pattern>/rest/*</url-pattern>
  </servlet-mapping>
...
```

You can find more info about this module and some rest client [here](rest-api)

# **HSQL database module**

This module, allows use **HSQL** as in-memory database with persistence to disk. This way you can use the database model AWE without having to perform an installation of a handle complex database like Oracle, SQL Server, ...

If you add this module to your application, the system will detect when the web application is deployed, if necessary create the model of the database tables, indexes, constraints, ...

> **Note:** You should have enabled the property **var.dbs.act=true** in `application.properties` for enable application database connection)

To use this module, the following steps are necessary:

- Add **hsql dependencies** to pom.xml descriptor.

```xml
<dependencies>
...
  <!-- HSQL database -->
  <dependency>
    <groupId>com.almis.awe</groupId>
    <artifactId>awe-hsql</artifactId>
    <version>${awe.version}</version>
  </dependency>
...
</dependencies>
```

- Add **start and stop services** in your `services.xml` (View [service definition](service-definition) for more info about services) to start the Hsql server when your web application start and shutdown the server when the application server is being stopped. 

```xml
<!-- HSQL internal database -->
<service id="initAWEDatabase" launch-phase="APPLICATION_START">
  <java classname="com.almis.awe.internalDB.controller.DBController" method="startHSQLDB" />
</service>
<service id="closeAWEDatabase" launch-phase="APPLICATION_END">
  <java classname="com.almis.awe.internalDB.controller.DBController" method="stopHSQLDB" />
</service>
```
> **Note:** These services must be defined at the beginning of the services.xml file.

- Add **specific HSQL properties** in your `application.properties` file

```txt
# Enable application database connection
var.dbs.act=true

# Database connection parameters
var.dbs=hsql
var.dbs.als=awedb
var.dbs.usr=SA
var.dbs.pas=
var.dbs.srv=
var.dbs.prt=
var.dbs.nam=awedb

################################################
# HSQL database
################################################
# Persist file path
var.dbs.persist.filepath=c:\\temp\\hsql\\
# Init sql script file in sql folder (Relative path)
var.dbs.persist.script.ini=sql/init-aweDB.sql
# Number of hsql database instance (Default value 0)
var.dbs.hsql.num=0
```
> **Note:** By default, if you used the archetype of AWE to create your Web Application project, the initialization sql script `init-aweDB.sql` is housed in the folder **sql** of resources path

![hsql-structure](images/hsql-structure.PNG)

# **Scheduler module**

The scheduler module allows you to launch scheduled jobs via shell commands or [AWE Maintain processes](maintain-definition).

For a quick start on how to use the scheduler module look at the **[Scheduler guide](scheduler-guide)**.

To use this module, you must follow the next steps:

- Add **scheduler dependencies** to pom.xml descriptor.

```xml
<dependencies>
...
  <!-- Scheduler -->
  <dependency>
    <groupId>com.almis.awe</groupId>
    <artifactId>awe-scheduler</artifactId>
    <version>${awe.version}</version>
  </dependency>
...
</dependencies>
```

- Add **start and stop services** in your `services.xml` (View [service definition](service-definition) for more info about services) to start/stop the scheduler module when application . 

```xml
<!-- Scheduler server -->
<service id="start-scheduler" launch-phase="APPLICATION_START">
  <java classname="com.almis.awe.scheduler.controller.SchedulerController" method="start" />
</service>
<service id="stop-scheduler" launch-phase="APPLICATION_END">
  <java classname="com.almis.awe.scheduler.controller.SchedulerController" method="stop" />
</service>
```



If the Scheduler needs to work in a cluster, we will have to modify the `quartz.properties` file to allow the clustering and add a source for the needed database to manage the scheduler instances along the cluster.

```xml
#============================================================================
# Configure Main Scheduler Properties
#============================================================================

org.quartz.scheduler.instanceName = AlmisClusteredScheduler
org.quartz.scheduler.instanceId = AUTO

#============================================================================
# Configure ThreadPool
#============================================================================

org.quartz.threadPool.class = org.quartz.simpl.SimpleThreadPool
org.quartz.threadPool.threadCount = 25
org.quartz.threadPool.threadPriority = 5

#============================================================================
# Configure JobStore
#============================================================================

org.quartz.jobStore.misfireThreshold = 60000

org.quartz.jobStore.class = org.quartz.impl.jdbcjobstore.JobStoreTX
org.quartz.jobStore.driverDelegateClass = org.quartz.impl.jdbcjobstore.oracle.OracleDelegate
org.quartz.jobStore.useProperties = false
org.quartz.jobStore.dataSource = myDS
org.quartz.jobStore.tablePrefix = QRTZ_

org.quartz.jobStore.isClustered = false
org.quartz.jobStore.clusterCheckinInterval = 20000

#============================================================================
# Configure Datasources
#============================================================================

org.quartz.dataSource.myDS.driver = oracle.jdbc.OracleDriver
org.quartz.dataSource.myDS.URL = jdbc:oracle:thin:@database.example.host:1521:oraXX
org.quartz.dataSource.myDS.user = <bbdduser>
org.quartz.dataSource.myDS.password = <bbddpassword>
org.quartz.dataSource.myDS.maxConnections = 5
org.quartz.dataSource.myDS.validationQuery=select 0 from dual
```

This file should be placed in `AWE Scheduler module -> src -> main -> resources`, if it's not, then create it.

To allow the clustering of the scheduler, we have to set the `org.quartz.jobStore.isClustered` porpertie to `true`, and configure a datasource for the scheduler.

By allowing the clustering, the scheduler instances will use the configured datasource to synchronize the job execution between them.


> **Note:** Never run clustering on separate machines, unless their clocks are synchronized using some form of time-sync service (daemon) that runs very regularly (the clocks must be within a second of each other).





> **Note:** Never start a non-clustered instance against the same set of database tables that any other instance is running against. Doing so will result in data corruption and erratic behavior.


The Quartz library needs some tables in order to work correctly depending on the configuration it is used.

To know more about the different kinf of jobStores to be used in the configuration, see the [Quartz documentation](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/tutorials/tutorial-lesson-09.html).

The tables to be applied to different kind of databases can be found by downloading quartz framework, under `docs-> dbTables` folder.

# **File manager module**

This module, allows  very smart filemanager to manage your files in the browser.

If you add this module to your application, you can do move, copy, rename, remove, zip, unzip, download and upload files... 


![filemanager](images/filemanager.gif)


> **Note:** You should have `web.xml` overwrite in your application. This module uses one property `filemanager.base.path` to configure the repository base path. You can change the path you want (/tmp by default).

To use this module, the following steps are necessary:


- Add **file manager dependency** to pom.xml descriptor.
```xml
    <dependency>
      <groupId>com.almis.awe</groupId>
      <artifactId>awe-filemanager</artifactId>
      <version>${project.version}</version>
    </dependency>
```


- Add **file manager servlet** to your `web.xml`file
```xml
  <!-- File manager servlet -->
  <servlet>
      <servlet-name>FileManagerServlet</servlet-name>
      <servlet-class>com.almis.awe.filemanager.servlet.FileManagerServlet</servlet-class>
      <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
      <servlet-name>FileManagerServlet</servlet-name>
      <url-pattern>/fm/*</url-pattern>
  </servlet-mapping>
```


- Create **new screen** with the widget awe-file-manager like `filemanager.xml`
```xml
<screen template="full" label="MENU_TEST_FILEMANAGER"
        xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
        xsi:noNamespaceSchemaLocation='../../sch/awe/screen.xsd'>
  <tag source="center">
      <widget type="awe-file-manager" id="file-manager" style="expand"/>
  </tag>
</screen>
```


- Add this screen as **new menu option** with your own local and the option file-manager
```xml
    <option name="filemanager-test" label="MENU_TEST_FILEMANAGER" screen="filemanager-test" icon="folder" />
    <option name="file-manager" screen="file-manager" invisible="true"/>
```


# **Sign up module**

This module allows a new user to sign up in the application login screen.

A new "Sign up" button will be displayed next to the "login" button that will guide the new user during the process. Once registered, a validation email will be sent with a link to validate the user account. Until the user validates his account by clicking on the link, he will not be able to access to the application. By default the link will be valid for 24 hours but can be configured using the project properties file.

To use this module, the must follow this steps:


- Add **sign up dependency** and **sign up overlay** in your `pom.xml` application descriptor file.
```xml
    <dependency>
      <groupId>com.almis.awe</groupId>
      <artifactId>awe-signup</artifactId>
      <version>${awe.version}</version>
      <type>war</type>
    </dependency>

    ....

    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-war-plugin</artifactId>
      <configuration>
        <failOnMissingWebXml>false</failOnMissingWebXml>
        <overlays>
          <overlay>
            <groupId>com.almis.awe</groupId>
            <artifactId>awe-signup</artifactId>
            <excludes>
              <exclude>WEB-INF/lib/*.*</exclude>
            </excludes>
          </overlay>
        </overlays>
      </configuration>
    </plugin>
```


- Add the sign up paths in the `library.properties`.

```xml
# Library Config File
# Configurates extra tools specifics

# Utilities list
lib.lst=app,signup,awe

...

# signup Paths
signup.acr=awe-signup
paths.signup=${signup.acr}
paths.signup.web=${signup.acr}
paths.signup.jss=${paths.signup.web}/js/
paths.signup.css=${paths.signup.web}/css/
paths.signup.doc=${paths.signup.web}/doc/
paths.signup.rep=${paths.signup.web}/rep/
```


- Add the **signup** and **user-registered** screens in the `public.xml` file.

```xml
  <option name="signup" screen="signup" invisible="true" />
  <option name="user-registered" screen="user-registered" invisible="true" />
```


- Configure this properties in your project properties file. This is the default configuration:

```xml
signup.validation.hours=24
signup.newuser.profile=-1 (required)
signup.validation.url= (required)
signup.validation.email.from=noreply@almis.com
```

`signup.validation.hours` are the maximum number of hours that the validation link will remain active.

`signup.newuser.profile` **(required)** is the profile of the new user. By default is set to -1 so this will produce an error if is not configurated in your application properties file.

`signup.validation.url` **(required)** is your application URL that will be use to compose the validation link sent to the user. By default is set to empty so this will produce an error if is not configurated in your application properties file. Example:

```xml
signup.validation.url=http://almweb2/AWE_V0.0/
```

`signup.validation.email.from` is the email address that will be shown in the validation email sent to the user.


