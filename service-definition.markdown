## Almis Web Engine - **[Basic Development Guide](basic-developer-guide)**

# **Service definition**

## Table of Contents

* **[Introduction](#introduction)**
* **[Global service structure](#global-service-structure)**
  * **[Java services](#java-services)**
      * [How to set parameter values from Java](#how-to-set-parameter-values-from-java)
  * **[Web services](#web-services)**
      * [Agent priority](#agent-priority)
* **[Complex examples](#complex-examples)**
  * **[Multiple maintain with sequences](#multiple-maintain)**

---

## **Introduction**

Service operations are valid to do specific treatments and calculations out of the AWE utilities.

Currently there are two types of services declared in the AWE Engine: **Java Services** and **Web Services**

> **Note:** All services are defined in the `Services.xml` file at **global folder**. View [project structure](basic-developer-guide#global-folder)  for more info.

## **Global service structure**

The xml structure of services is:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<services xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation = "../../sch/services.xsd">
  <service id="[Service Id]">
    <java classname="[Java class]" method="[Java method]">
      <service-parameter type="[Type]" name="[Parameter name]" />
      ... (More <service_parameter>)
    </java>
  </service>
  <service id="[Service Id]">
    <web name="[Service web name]" type="[Type]">
      <service-parameter type="[Type]" name="[Parameter name]" />
      ... (More <service_parameter>)
    </web>
  </service>
  ... (More <service>)
</services>
```

For even more simplify the development of services, not all elements are required.


| Element     | Use      | Multiples instances    | Description                                        |
| ----------- | ---------|------------------------|----------------------------------------------------|
| services | **Required**| No | Root element of services xml file|
| [service](#service-element) | **Required**| Yes |It outlines the service. Also describes the **kind of service** (java service or web service)  |
| [java](#java-element) | **Optional**| No | Used to define java services  |
| [web](#web-element) | **Optional**| No | Used to define web services  |
| [service-parameter](#service-parameter-element) | **Optional**| No | Used to pass parameters to service  |

### Service element

Service element has the following attributes:

| Attribute   | Use      | Type      |  Description                    |   Values                                           |
| ----------- | ---------|-----------|---------------------------------|----------------------------------------------------|
| id | **Required** | String | Name of service |  **Note:** The id must be unique          |
| launch-phase | Optional | String | Launch the service in some application points | `APPLICATION_START`, `APPLICATION_END`, `CLIENT_START`, `CLIENT_END` |

### Java element

Java element has the following attributes:

| Attribute   | Use      | Type      |  Description                    |   Values                                           |
| ----------- | ---------|-----------|---------------------------------|----------------------------------------------------|
| classname | **Required** | String | Class name of java service |  Ex.: `classname="com.almis.awe.core.services.controller.AccessController"`
| method | **Required**| String | Method name of class to be executed | Ex.: `method="login"` |

### Web element

Web element has the following attributes:

| Attribute   | Use      | Type      |  Description                    |   Values                                           |
| ----------- | ---------|-----------|---------------------------------|----------------------------------------------------|
| name | **Required** | String | Name of web service | **Note:** Must be unique  |
| type | **Required**| String | Type of service web. (DATA or MAINTAIN) | **DATA**: Returns if service output is valid and a list of data - **MAINTAIN**: Maintain web services (only returns if output is valid or invalid messages) |
| timeout| Optional | Number | Used to set a timeout value when service is executed | The value of timeout is in **milliseconds** |
| cacheable | Optional | Boolean | Used to set service as cacheable | Default value is `false` |

### Service parameter element

The service parameter element are paramaters passed  from query or maintain to service. Has the following attributes:

| Attribute   | Use      | Type      |  Description                    |   Values                                           |
| ----------- | ---------|-----------|---------------------------------|----------------------------------------------------|
| name | **Required** | String | Name of service parameter | **Note:** Must be unique  |
| type | **Required**| String | Type of service parameter | The possible values are: `STRING`, `INTEGER`, `FLOAT`, `DOUBLE`, `DATE`, `TIME` or `TIMESTAMP` |
| value | Optional| String | To set the parameter with a static value |   |

## **Java services**

Are services to execute `java` code. Its xml structure is:

```xml
<service id="[service_name]">
  <java classname="[service_classname]" method="[service_method]">
    <service-parameter type="String" name="[parameter_name]"/>
    ... (more service parameters)
  </java>
</service>
```

### Java service examples

Service definition with parameters

```xml
<!-- Store a session variable -->
<service id="insertSchedulerTask">
  <java classname="com.almis.awe.scheduler.controller.SchedulerController" method="insertSchedulerTask">
    <service-parameter name="IdeTsk" type="INTEGER" />
    <service-parameter name="SendStatus" type="INTEGER" list="true" />
    <service-parameter name="SendDestination" type="INTEGER" list="true" />
  </java>
</service>

```

Java class definition with parameters

```java
package com.almis.awe.scheduler.controller;

public class SchedulerController extends AWEController {
  /**
   * Insert and schedule a new task
   *
   * @param taskId Task identifier
   * @param sendStatus Status to send list
   * @param sendDestination Destination target list
   * @return ServiceData
   * @throws AWException
   */
  public ServiceData insertSchedulerTask(Integer taskId, List<Integer> sendStatus, List<Integer> sendDestination) throws AWException {
    return manager.insertSchedulerTask(taskId, sendStatus, sendDestination);
  } 
}
```

Service definition without parameters

```xml
<!-- Get screen configuration at begining-->
<service id="LoaScrCfg" launch-phase="APPLICATION_START">
  <java classname="com.almis.awe.core.services.controller.ScreenController" method="initScreenConfigurations"/>
</service>
```

Java class definition without parameters

```java
package com.almis.awe.core.services.controller;

public class ScreenController extends AWEController {
  /**
   * Initialize singleton with screens configurations info
   *
   */
  public void initScreenConfigurations() {
    /* Variable definition */
    ScreenManager mgr = new ScreenManager();

    /* Launch function call */
    mgr.initScreenConfigurations();
  } 
}
````

### How to set parameter values from Java

There is the procedure to set set query and maintain variable values in Java.

**Java Service**

```java
  import com.almis.awe.core.util.ContextUtil;

  public class UserManager extends AWEManager { 

    /**
     * Get user information
     *
     * @param nif
     * @return ServiceData
     */
    private ServiceData getUserData(String id) throws AWException {
      DataList userData = null;
      ServiceData srvDat = null;

      ContextUtil.getContext().setParameter("opeId", id);
      DataList userData = new DataController().launchQuery("getUserData");
      
      return userData.getServiceData();
    }
  }

```

**Query definition**

```xml
<query id="getUserData">
  <table id="ope" alias="o" />
  <field id="l1_nom" alias="nom" table="o" />
  <field id="l1_lan" alias="lan" table="o" />
  <field id="EmlSrv" alias="eml" table="o" />
  <field id="OpeNam" alias="nam" table="o" />
  <where>
    <and>
      <filter field="IdeOpe" table="o" condition="=" variable="OpeId">
    </and>
  </where>
  <variable id="OpeId" type="STRING" name="opeId" />
</query>

```

>**Note:** This method of setting values of query and maintain variables is not recommended. It only has to be used in exceptional cases.

## **Web services**

Are services to call **ALU** Web services. Its xml structure is:

```xml
<service id="[service_name]">
  <web name="[web_service_name]" type="[web_service_type]" timeout="[time_out_ms]">
    <service-parameter type="String" name="[parameter_name]"/>
    ... (more service parameters)
  </web>
</service>
```

### Agent priority

There are two levels of priority when running web services, **high** and **low** priority. By default, all agents are high priority. It can specify that an agent has to run in a low priority agent if the service has set the timeout property.

>**Note:** To set the number of non-priority there must be property `wbs.agn.pri.per` in `services.properties` file, which specifies the percentage of priority agents.


### Web service examples

```xml
<!-- GET BACKOFFICE NUMBER -->
<service id="BocNum">
  <web name="BilGetBoc" type="DATA">
    <service-parameter type="STRING" name="ent" />
    <service-parameter type="STRING" name="suc" />
    <service-parameter type="STRING" name="sns" />
    <service-parameter type="STRING" name="cap" />
    <service-parameter type="STRING" name="prd" />
  </web>
</service>
```

```xml
<!-- CONTROL CORRESPONSAL -->
<service id="BilCtlCrr">
  <web name="BilCtlCrr" type="MAINTAIN">
    <service-parameter type="STRING" name="Ent" />
    <service-parameter type="STRING" name="Liq" />
    <service-parameter type="STRING" name="Crr" />
  </web>
</service>
```

## **Complex examples**

This section shows somme complex examples of services that have been developed in final applications

## **Multiple maintain with sequences**

The following example shows a target which has three "Inserts" in three tables that are linked to each other with foreign keys. Some logic has to be developed and each maintain has to be executed one by one, controlling the transaction and doing a rollback in case something has gone wrong. 

The maintain is defined as follows: 

```xml
  <target name="OreInsOreRep">    
    <insert>
      <table id="OreRep"/>
      <field id="IdeOreRep" sequence="RepKey" variable="VarIdeOreRep"/>
      <field id="IdeOreCfgEtt" variable="VarIdeOreCfgEtt"/>
      <field id="RepYea" variable="VarRepYea"/>
      <field id="RepMon" variable="VarRepMon"/>
      <variable id="VarIdeOreRep" type="INTEGER" name="VarIdeOreRep"/>
      <variable id="VarIdeOreCfgEtt" type="INTEGER" name="VarIdeOreCfgEtt"/>
      <variable id="VarRepYea" type="INTEGER" name="VarRepYea"/>
      <variable id="VarRepMon" type="INTEGER" name="VarRepMon"/>
    </insert>
    <insert>
      <table id="OreCalDtaEst"/>
      <field id="IdeOreRep" variable="VarIdeOreRep"/>
      <field id="IdeOreCalDtaEst" variable="VarIdeOreCalDtaEst"/>
      <field id="IdeOreCfgEst" variable="VarIdeOreCfgEst"/>
      <variable id="VarIdeOreRep" type="INTEGER" name="VarIdeOreRep"/>
      <variable id="VarIdeOreCalDtaEst" type="INTEGER" name="VarIdeOreCalDtaEst"/>
      <variable id="VarIdeOreCfgEst" type="INTEGER" name="VarIdeOreCfgEst"/>
    </insert>  
    <insert multiple="true">
      <table id="OreCalDtaEstKey"/>
      <field id="IdeOreRep" variable="VarIdeOreRep"/>
      <field id="IdeOreCalDtaEst" variable="VarIdeOreCalDtaEst"/>
      <field id="IdeOreCalDtaEstKey" sequence="CalDtaEstKeyKey" variable="VarIdeCalDtaEstKey"/>
      <field id="IdeOreCfgEst" variable="VarIdeOreCfgEst"/>
      <field id="IdeOreCfgEstKey" variable="VarIdeOreCfgEstKey"/>
      <field id="Amn" variable="VarAmn"/>
      <field id="Ccy" variable="VarCcy"/>
      <variable id="VarIdeOreRep" type="INTEGER" name="VarIdeOreRep"/>
      <variable id="VarIdeOreCalDtaEst" type="INTEGER" name="VarIdeOreCalDtaEst"/>
      <variable id="VarIdeCalDtaEstKey" type="INTEGER" name="VarIdeCalDtaEstKey"/>
      <variable id="VarIdeOreCfgEst" type="INTEGER" name="VarIdeOreCfgEst"/>
      <variable id="VarIdeOreCfgEstKey" type="INTEGER" name="VarIdeOreCfgEstKey"/>
      <variable id="VarAmn" type="FLOAT" name="VarAmn"/>
      <variable id="VarCcy" type="STRING" name="VarCcy"/>
   </insert>  
 </target>  

```

In the java services, we need to do the following steps: 

1.  Get the maintain object
2.  Get the connection and set autocommit as "false"
3.  Develop the logic and run each maintain one by one (in this case it is done inside a "for")
4.  At the end, after launching all the maintains, do the commit of the transaction
5.  Control the exceptions that could happen and make a rollback inside the "catch" block

Taking into account the mentioned steps, an example could be as follows: 

```java
...
       Connection con = SQLUtil.getConnection();

        con.setAutoCommit(false);

        Target maintainOreInsOreRep = (Target) ElementSingleton.getInstance().getElement(EngineType.MAINTAIN, <MY_MAINTAIN>);        
      
        for (int rowIndex = 0; rowIndex < sizeDatalist; rowIndex++) {
          
             ...
              
              maintainOreInsOreRep.getQuery(0).launchMaintain(con,rowIndex);
              
             ...
      
              maintainOreInsOreRep.getQuery(1).launchMaintain(con,rowIndex);
              
             ...
              
              maintainOreInsOreRep.getQuery(2).launchMaintain(con,rowIndex);
  
             ...
            
            }
            
        }

      con.commit();
        
    } catch (AWException e) {

        con.rollback();
      
             ...
       <RETURN ERROR MESSAGE>
    }


``` 