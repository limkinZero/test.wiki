### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - February 2016**

## **AWE v2.2**

**#41973** - Development - AWE v2.2 - OOV  (Aitor Ugarte - 10/02/2016)

Upgrade AWE to jasper 6.1.0 version

 (Aitor Ugarte - 10/02/2016)

> Change AWE version in tools.properties.file:
>
>```
>tools.jasper.ver=6.1.0
>tools.jasper.home=${tools.basedir}/jasper/${tools.jasper.ver}
>tools.jasper.lib=${tools.jasper.home}/lib
>tools.jasper.lib.jar=${tools.jasper.lib}/jasperreports-${tools.jasper.ver}.jar;
>${tools.jasper.lib}/DynamicJasper-5.0.3.jar;
>${tools.jasper.lib}/itext-2.1.7.jar;
>${tools.jasper.lib}/jaxen-1.1.6.jar;
>${tools.jasper.lib}/poi-3.12.jar;
>${tools.jasper.lib}/xalan-2.6.0.jar;
>${tools.jasper.lib}/dom4j-1.6.jar
> ```
>
> When a desktop application gets this task, .ini and configuration files have to be modified in order to add the libraries of the new jasper version in the application classpath.
>
> When WTM gets this task, change development file and release note generation code in order to export to docx format instead of exporting to rtf. Ask Aitor Ugarte for this impact.

**#42034** - Installation - AWE v2.2 (Aitor Ugarte - 15/02/2016)

Generate new bug fixing

 (Ruben Gil - 22/02/2016)

> Generated AWE V2.2.BF325.

---

## **AWE v3.1**

**#41909** - Bug - AWE v3.1 (Borja Unda - 04/02/2016)

Type `STRINGN` is not recovering well the list values. See the treatment for the `STRING` type

 (Pablo Javier García Mora - 04/02/2016)

**#41907** - Bug - AWE v3.1 - AWE Widgets (Aitor Ugarte - 04/02/2016)

> An error is shown when trying to set a value returned by a query to a suggest type criterion
> The dependency that tries to update the suggest value is defined as follows:
>  
> ```xml
> <dependency source-type="action" initial="true">
>   <dependency-element id="Txt" condition="eq" value="rellenaSuggest"/>
>   <dependency-action type="server" server-action="value" target-action="PrnAct" target="Sug"/>
> </dependency>
> ```
> 
> The javascript error is the following one:
> 
> ```java
> TypeError: Cannot read property 'length' of undefined
> at Object.Control.formatDataList (?serverAction=full-screen-js:104366)
> at Scope.scope.getSpecificFields (?serverAction=full-screen-js:172986)
> at Object.scope.api.getSpecificFields (?serverAction=full-screen-js:109779)
> at Object.ServerData.launchServerAction (?serverAction=full-screen-js:86051)
> at Object.FormActions.server (?serverAction=full-screen-js:104655)
> at ?serverAction=full-screen-js:105020
> at Scope.$broadcast (?serverAction=full-screen-js:40697)
> at Object.Utilities.publish (?serverAction=full-screen-js:80622)
> at Object.Action.launchAction (?serverAction=full-screen-js:84734)
> at ?serverAction=full-screen-js:84747
> ```

 (Pablo Javier García Mora - 04/02/2016)

**#41923** - Bug - AWE v3.1 (Fernando Burillo - 04/02/2016)

Use variable sessions with dates with suitable type
Session variable are kept as String type and when a variable with a date is used as parameter of a query or maintain there are problems with the format. The variable should be stored with the right type and use such at the parameter.

 (Fernando Burillo - 05/02/2016)

**#41931** - Development - AWE v3.1 - AWE Screen Engine (Pablo Javier García Mora - 05/02/2016)

Add a new attribute in dependencies to know the number of selected elements in a multiselection criterion like select multiple or suggest multiple.

 (Pablo Javier García Mora - 05/02/2016)

> Added a new attribute:
> - `selectedValues`
> 
> See more at:
> 
> https://git.almis.com/awe-team/awe/wikis/dependencies#attributes

**#41932** - Development - AWE v3.1 - AWE Configuration (Pablo Javier García Mora - 05/02/2016)

Make the loading timeout of screen phases to be defined in settings

 (Pablo Javier García Mora - 05/02/2016)

> Added a new property:
> 
> ```
> # Loading timeout
> var.scr.loa.tim=10000
> ```

**#41957** - Bug - AWE v3.1 (Aitor Ugarte - 09/02/2016)

Radio buttons are not working ok
It seems the last radio button is selected always. Although we retrieve a value for one of the radio buttons it doesn't select the one it should select.

 (Pablo Javier García Mora - 09/02/2016)

**#41966** - Bug - AWE v3.1 - AWE AngularJS engine (Isaac Serna Gómez - 09/02/2016)

Radio button components are not sent as parameters on server-print actions

 (Pablo Javier García Mora - 09/02/2016)

**#41969** - Bug - AWE v3.1 (Borja Unda - 10/02/2016)

Review the "Reload" action because is not working as expected.

 (Pablo Javier García Mora - 10/02/2016)

**#41946** - Installation - AWE v3.1 (Aitor Ugarte - 08/02/2016)

Get last bug fixing of ADE 1.0

 (Ruben Gil - 11/02/2016)

> Updated to ADE V1.0.BF11 (1.0.12).

**#41988** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 11/02/2016)

Radio button dependencies block screen load

 (Pablo Javier García Mora - 11/02/2016)

**#41919** - Installation - AWE v3.1 (Pablo Javier García Mora - 04/02/2016)

Generate a new AWE BF
There is a database script that must be applied on final applications
 
 (Ruben Gil - 11/02/2016)

Generated AWE V3.1.BF324 (3.1.3).

**#41965** - Development - AWE v3.1 - Scheduler (David Fuentes - 09/02/2016)

Add basic batch launcher tasks to the scheduler
Add the ability to launch the given batch in the configured server.

 (David Fuentes - 11/02/2016)

**#41984** - Development - AWE v3.1 - Scheduler (David Fuentes - 11/02/2016)

Add properties file for the scheduler to allow clustering.

 (David Fuentes - 11/02/2016)

**#42038** - Bug - AWE v3.1 (Marcos Vaquero - 16/02/2016)

Problem with watchers while initializing checkbox with initial dependencies

 (Pablo Javier García Mora - 16/02/2016)

**#42040** - Bug - AWE v3.1 - AWE AngularJS engine (Isaac Serna Gómez - 16/02/2016)

Actions don't update component radio values
When a dependency is triggered to launch an action which updates a component radio value, it doesn't update it's value in spite of the callback gets the correct format and value.

 (Pablo Javier García Mora - 16/02/2016)

**#42063** - Bug - AWE v3.1 - AWE Screen Engine (Pablo Javier García Mora - 17/02/2016)

Target actions with `initial-load="value"` are launched twice

 (Pablo Javier García Mora - 17/02/2016)

**#42127** - Development - AWE v3.1 - AWE Data Engine (Pablo Javier García Mora - 24/02/2016)

Add the `INSERT INTO SELECT` statement

 (Pablo Javier García Mora - 24/02/2016)

> Added a new attribute on insert statements:
> * `query`
> 
> See more at:
> 
> https://git.almis.com/awe-team/awe/wikis/maintain-definition#insert-into-select

**#42153** - Development - AWE v3.1 - AWE Data Engine (Pablo Javier García Mora - 25/02/2016)

Allow the definiton of fields as variables or values in queries

 (Pablo Javier García Mora - 25/02/2016)

> The field attributes
> * `variable`
> * `value`
> 
> Can now be used as part of a query:
> 
> https://git.almis.com/awe-team/awe/wikis/query-definition#field-element
