### Almis Web Engine - **[Configuration guide](configuration-guide-awe-4.0)**
---

# **AWE Modules for AWE 4.0**
---

## Table of Contents

* **[Introduction](#introduction)**
* **[HSQL database module](#hsql-database-module)**
* **[File manager](#file-manager-module)**

# **Introduction**

AWE has a number of modules or plugins available to integrate with different systems in order to allow your application get new features. These modules are completely optional.

Developers used to work with AWE 3.2 must remember some plugin installation is slightly different in AWE 4.0

# **HSQL database module**

This module allows to use **HSQL** as in-memory database with persistence to disk. You can use the AWE database model without having to perform an installation of a complex database like Oracle, SQL Server.

If added to your application, system will detect when the web application is deployed, and if necessary will create database tables, indexes, constraints and etcetera.

In this case, unlike in 3.2, hsql dependency is contained on the awe-boot-starter dependency. These are the steps to use HSQL in 4.0:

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
> **Note:** These services must be defined at the very beginning of the services.xml file.

- You need to check if **specific HSQL properties** are on your `application.properties` file. Awe-boot archetype will normally do this for you, but just in case, yo should ensure they are correct.

```txt
# Database HSQL
awe.database.connection.type=hsql
spring.datasource.jndi-name=
spring.datasource.platform=hsqldb
spring.datasource.url=jdbc:hsqldb:file:${user.home}/db/*name-of-your-project*
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.hsqldb.jdbc.JDBCDriver
spring.datasource.continue-on-error=true
spring.datasource.schema=classpath:sql/schema-hsqldb.sql
spring.datasource.data=classpath:sql/data-hsqldb.sql
```

You can modify these parameter on your own, whenever your app needs to.

> **Note:** By default, if you used the archetype of AWE to create your Web Application project, the initialization sql scripts are located in the folder **sql** of resources path. They initialize AWE database model on it's start up. **They are compulsory for the correct behavior of AWE**

![hsql-structure_4.0](/uploads/f1109f9644897194776d4c076412d156/hsql-structure_4.0.PNG)

> **Note:** If you need to load any other script of your preference to HSQL DB, just edit these scripts. 