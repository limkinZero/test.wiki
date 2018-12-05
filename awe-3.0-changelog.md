### Almis Web Engine - **[Home](home)**
---

# **AWE 3.0 Changelog**

## **AWE v3.0**

## **AWE v3.0.329 (Generated on 04/04/2016)**

**AWE v3.0 - AWE Widgets (Generated on 04/04/2016  - Finished on 04/04/2016 )**

Add missing numeric validations

Add validation for numeric inputs like "lower than" or "lower or equal than".

**AWE v3.0 - AWE Widgets (Generated on 26/01/2016  - Finished on 04/04/2016 )**

New validation for see if a number is a multiple of another.

**AWE v3.0 (Generated on 04/04/2016  - Finished on 04/04/2016 )**

Generate new bug fixing of AWE 3.0

## **AWE v3.0.327 (Generated on 15/03/2016)**

**AWE v3.1 - Developer (Generated on 25/11/2015  - Finished on 10/03/2016 )**

Add a search on all project screens to check if there are any labels without locals



**AWE v3.0 - AWE Widgets (Generated on 15/03/2016  - Finished on 15/03/2016 )**

When a line of a grid "send-operations" is deleted no strikethrough content is displayed anymore.



**AWE v3.0 (Generated on 02/03/2016  - Finished on 15/03/2016 )**

Generate new bug fixing of AWE 3.0

## **AWE v3.0.322 (Generated on 11/12/2015)**
**AWE v3.1 - AWE Screen Engine (Generated on 01/12/2015  - Finished on 02/12/2015 )**

Allow to define a style for the dropdown menu on info elements

## **AWE v3.0.321 (Generated on 01/12/2015)**

**AWE v3.1 - AWE Screen Engine (Generated on 20/10/2015  - Finished on 20/10/2015 )**

Allow sorting by absolute value in pivot table

**AWE v3.0 - AWE Screen Engine (Generated on 26/10/2015  - Finished on 26/10/2015 )**

Make easier to create client actions in server

Add methods as addParameter or addClientAction instead of creating new Parameter, etc..

Added new methods to ServiceData, ClientActionSet and ClientAction:

ClientAction: addParameter method to simply add a new parameter

ClientActionSet and ServiceData: addClientAction to simply add a clientAction

**AWE v3.0 - AWE Screen Engine (Generated on 26/10/2015  - Finished on 26/10/2015 )**

Refactor access management to make it overwritable in rest module

Currently access management is not overwritable in rest module, as it launches accessController instead of a maintain method

Created two new maintain targets: login and logout, which are overwritable in applications

**AWE v3.0 - AWE Data Engine (Generated on 29/10/2015  - Finished on 29/10/2015 )**

Fix error get jndi datasource in websphere server

**AWE v3.0 (Generated on 29/10/2015  - Finished on 29/10/2015 )**

When sending radio button value to the server it is sent as a Json Array

It doesn't make sense because in a radio button group, only one of the options can be selected so the value will always be a string

**AWE v3.1 - AWE Screen Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Add an attribute to grids to send all data to the server

Editable grids will now NOT send all values unless send-all attribute is set to 'true'

**AWE v3.1 - AWE Data Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Apply transform and translate to services output in query management

**AWE v3.1 - AWE Screen Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Improve the initial load of screens as there are some screens that don't launch initial dependencies on slow loading

**AWE v3.1 - AWE Screen Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Selecting more than one value in select multiple or suggest multiple doesn't launch dependencies

**AWE v3.1 - AWE Maintain Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Change DELETE keyword to DELETE FROM to make it SQL standard

**AWE v3.1 - AWE Configuration (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Add a cache header to text/plain files

**AWE v3.1 - AWE Data Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Improve the DataList API to add, update and remove rows

**AWE v3.1 - AWE Data Engine (Generated on 02/11/2015  - Finished on 06/11/2015 )**

Generate an API to access enumerated files

**AWE v3.1 - AWE Widgets (Generated on 10/11/2015  - Finished on 13/11/2015 )**

Add new attribute in grids for custom waiting icon

**AWE v3.1 - AWE Data Engine (Generated on 12/11/2015  - Finished on 13/11/2015 )**

Add a method on DataController to retrieve the next key for a sequence

**AWE v3.1 - AWE AngularJS engine (Generated on 13/11/2015  - Finished on 13/11/2015 )**

Restrict dependency element conditions

Currently the condition attribute of dependency element is a free text. Restrict the attribute value to the available values.

WARNING! Dependency element conditions have changed.

See possible values at:

https://wiki.almis.com/awe-team/awe/wikis/dependencies#dependency-element-attributes

To fix these impacts apply the following replacements on the screen xml folder:

condition="==" to condition="eq"

condition="!=" to condition="ne"

condition="&gt;" to condition="gt"

condition=">" to condition="gt"

condition="&lt;" to condition="lt"

condition="&gt;=" to condition="gte"

condition=">=" to condition="gte"

condition="&lt;=" to condition="lte"

**AWE v3.1 (Generated on 13/11/2015  - Finished on 13/11/2015 )**

Issue in multisuggest when deleting the last element

When you delete the last element on a multisuggest list and you have a dependency on this element, the dependency is launched, but the condition is not triggered

**AWE v3.1 - AWE Widgets (Generated on 13/11/2015  - Finished on 13/11/2015 )**

Remove loading visual line element in components with autorefresh attribute

Change this action to async stack

**AWE v3.0 - AWE Data Engine (Generated on 17/11/2015  - Finished on 18/11/2015 )**

If we write any value (not date) in a date type criterion and move the focus, the shown value and the selected are different

The steps are as follows (this is an example):
- Write "4" value in a date type criterion
- Move the focus outside the criterion
- The value that is shown in the criterion is the current date but the internal value ('selected' attribute of the scope) is "4". So we expect to send current date to the server but it is sending the value that we have previously written.

**AWE v3.1 - AWE Data Engine (Generated on 17/11/2015  - Finished on 19/11/2015 )**

Add new transform type to ArrayNode

**AWE v3.1 - AWE Screen Engine (Generated on 17/11/2015  - Finished on 19/11/2015 )**

Add visibility attribute to columns to allow change initial visibility of components

**AWE v3.1 - AWE Data Engine (Generated on 17/11/2015  - Finished on 19/11/2015 )**

Standardize translate and transform operations between services

**AWE v3.1 - AWE Widgets (Generated on 17/11/2015  - Finished on 19/11/2015 )**

Fix initial loading of show and hide column dependencies

Sometimes the columns with show/hide dependencies doesn't work quite well

**AWE v3.1 - AWE Widgets (Generated on 17/11/2015  - Finished on 19/11/2015 )**

Allow to show/hide column components

Currently a show/hide dependency over a column with a component hides the column, but not the component. Add a way to allow showing or hiding the component

WARNING: show/hide dependencies on columns with component MUST be changed to show-column/hide-column to show/hide columns. Otherwise show/hide dependencies will show/hide the components, but NOT the column

**AWE v3.0 (Generated on 24/11/2015  - Finished on 24/11/2015 )**

When generating a specific report and sending it by mail it is not working ok

The first time it is not attaching the report and each time we try to send it, it is generating the document twice

If any java souce uses exportReport method, it has to be modified because now it returns a ServiceData object instead of a ClientAction ArrayList.

Old: serviceData.setClientActionList(exportReport(adeController, printingActions));

New: serviceData = exportReport(adeController, printingActions);

If there is any doubt ask Aitor Ugarte.

**AWE v3.0 (Generated on 23/11/2015  - Finished on 24/11/2015 )**

Refresh of the screen you are place in when menu option is clicked.

**AWE v3.1 - AWE Widgets (Generated on 23/11/2015  - Finished on 24/11/2015 )**
Add the ability to change any component attribute with a dependency

**AWE v3.1 - AWE Widgets (Generated on 23/11/2015  - Finished on 24/11/2015 )**

Add an attribute to grids to retrieve modified rows on multioperation grids

**AWE v3.0 (Generated on 06/11/2015  - Finished on 25/11/2015 )**

Possibility to put a label of a criterion next to it instead of above it

In order to minimize the height of the criteria would be interesting to have the posibility to put a label of a criterion next to it instead of above it.

**AWE v3.1 - AWE Data Engine (Generated on 27/11/2015  - Finished on 26/11/2015 )**

Refactor DataController to add internal column ID in Datalist

**AWE v3.1 - AWE Widgets (Generated on 29/11/2015  - Finished on 30/11/2015 )**

Enable show-weekends attribute on "column" tag

Add to screen.xsd the possibility to set "show-weekends" attribute to use with component date

**AWE v3.1 - AWE Data Engine (Generated on 30/11/2015  - Finished on 30/11/2015 )**

Add autorefresh and autoload attributes in criteria element

**AWE v3.0 (Generated on 01/12/2015  - Finished on 01/12/2015 )**

Generate new bug fixing of AWE 3.0

**AWE v3.1 - AWE Widgets (Generated on 01/12/2015  - Finished on 02/12/2015 )**

Allow enabling autorefresh with a dependency

**AWE v3.1 - Scheduler (Generated on 17/11/2015  - Finished on 03/12/2015 )**

AWE Scheduler: Generate a new task on quartz when storing the task data

**AWE v3.1 - Scheduler (Generated on 02/12/2015  - Finished on 03/12/2015 )**

Add different ways to create a task schedule.

**AWE v3.0 - AWE Document Engine (Generated on 04/12/2015  - Finished on 04/12/2015 )**

Generate a new application parameter to specify vertical margin and take into account in document generation

Default value will be 0 pixels

**AWE v3.0 - AWE Widgets (Generated on 04/12/2015  - Finished on 04/12/2015 )**

Modify the prevRowValue function to support calling it from other rows than the selected one.

At the moment, the prevRowValue function is only useful when the row that calls it is the selected one. When it is not, the function still looks for the row previous to the selected one. It is necessary to modify the method in order to support calling it from different rows than the selected one.

**AWE v3.1 - AWE Widgets (Generated on 04/12/2015  - Finished on 09/12/2015 )**

Add an action to change a value from a grid cell

**AWE v3.1 - AWE Widgets (Generated on 04/12/2015  - Finished on 09/12/2015 )**

Allow a dependency element to avoid launch a dependency (avoid checking the element changes)

It's very useful when you want to have an element on a formula but you don't want this element to launch the dependency to avoid loops

**AWE v3.1 - Scheduler (Generated on 10/12/2015  - Finished on 10/12/2015 )**

Create services to pause and resume Tasks

**AWE v3.0 (Generated on 08/12/2015  - Finished on 10/12/2015 )**

Undesired behaviour when pressing "intro" key while editing grid lines inside a dialog

Weird behaviour on "intro" key press. The dialog is closed and editing line is not validated neither its value saved.

**AWE v3.1 - Scheduler (Generated on 10/12/2015  - Finished on 10/12/2015 )**

Create new table for average time calculi of each task

**AWE v3.1 - Scheduler (Generated on 09/12/2015  - Finished on 11/12/2015 )**

Create a scheduler Job from the database retreived datalist, and add the needed parameters to the Job context.

Create a Job from it's stored data when it's inserted.

Add the needed parameters and data to the Job by adding them to the Jobs datamap from the trigger listener when the Job is going to be executed.

**AWE v3.0 (Generated on 02/12/2015  - Finished on 11/12/2015 )**

Get the last bug fixing of ADE 1.0

**AWE v3.1 (Generated on 11/12/2015  - Finished on 11/12/2015 )**

Fix encode utf-8 mail body

**AWE v3.0 (Generated on 02/12/2015  - Finished on 11/12/2015 )**

Generate a new bug fixing

## **AWE v3.0.320 (Generated on 19/10/2015)**

## **AWE v3.0.318 (Generated on 06/10/2015)**
**AWE v3.0 - AWE Security (Generated on 21/09/2015  - Finished on 21/09/2015 )**

Fix bug  Ldap authentication
Also, fix log traces


**AWE v3.1 - AWE Services (Generated on 24/09/2015  - Finished on 24/09/2015 )**

Standardize AWE constant values (all in uppercase)

For all these enumerated types:
AnswerType, AcceptedParameterType, NumericType, AlignType, EngineType, StyleDocumentType, AttributeRestrictionType, EmailMessageType
All values must be in uppercase (i.e. AnswerType.error -> AnswerType.ERROR)
With those types call the method getEnum instead of valueOf

**AWE v3.0 (Generated on 28/09/2015  - Finished on 28/09/2015 )**

Modify sendReport method in DocumentManager.java to get a maintain id from a parameter and launch it.

Necessary to generate documents for Cll and send them to an email contact using adeController

Will be necessary to pass a new parameter to sendReport method in DocumentManager.java class. This parameter is the maintain-id that will be launch. If null is passed will work like previously, calling to "SndRep" maintain.

Any doubt contact with Borja Unda.

**AWE v3.0 - AWE Document Engine (Generated on 28/09/2015  - Finished on 28/09/2015 )**

Bug: Error printing Celldata with Object type

**AWE v3.0 - AWE Configuration (Generated on 28/09/2015  - Finished on 28/09/2015 )**

Bug: Change logging file appender by user

Use route util of logj42 loggin framework for create differents file appender by user

The file log4j2.xml has been changed. You can use the file of AWE.

**AWE v3.1 - AWE Developer Tools (Generated on 16/09/2015  - Finished on 29/09/2015 )**

Sql extractor engine

A tool to execute sql queries from final aplication in the client.

- If final clients wants to use this tool, they have to include a link to this page in their menu like this ->
<option name="sqlExtractor" label="MENU_SQL_EXTRACTOR" screen="sqlExtractor" icon="database"/>
- If final application clients want to do more than select ( insert, update, delete ). They have to overwrite print function service like in FMB.

more Info -> https://wiki.almis.com/awe-team/awe/wikis/sql-extractor-engine.markdown

<service id="selectExtract">

<java classname="com.almis.fmb.services.controller.SqlExtractorController" method="extractData" >
<service-parameter name="select" type="STRING"/>
</java>
</service>

and add JAVA clases.


More info in the wiki -> https://wiki.almis.com/awe-team/awe/wikis/sql-extractor-engine.markdown

** AWE v3.0 - AWE Developer Tools (Generated on 24/09/2015  - Finished on 02/10/2015 )**

Show new literal translations automatically

After creating a literal with the literal-manager tool, it is necessary to search for it in order to see the translations.

In order to automate this process, after creating the literal, the lower grids should be updated automatically and the translations displayed without user interaction.

**AWE v3.0 - AWE Data Engine (Generated on 06/10/2015  - Finished on 06/10/2015 )**

Fix error generating session token
Change separator character for tken generation


**AWE v3.0 (Generated on 06/10/2015  - Finished on 06/10/2015 )**

Generate new BF of ADE 1.0 and AWE 3.0

## **AWE v3.0.317 (Generated on 17/09/2015)**

**AWE v3.0 (Generated on 11/09/2015  - Finished on 11/09/2015 )**

Fix problems with number of opened cursors with jdbc batches
Close statements each time a bath is executed


**AWE v3.0 (Generated on 15/09/2015  - Finished on 15/09/2015 )**

Add more test cases in selenium tests

Some errors have been detected in applications that use AWE. It is needed to add these cases in AWE tests in order to detect possible errors. The test cases are the following ones.


- Check grid data including row number
- Suggest type criterion that loads its value from another criterion, using an initial dependency
- Multiple maintains that have STRINGN type variables


**AWE v3.0 (Generated on 15/09/2015  - Finished on 15/09/2015 )**

Passing type Float parameters.

When passing type float parameters, If the parameter value is negative is not doing the conversion properly.


**AWE v3.0 (Generated on 15/09/2015  - Finished on 16/09/2015 )**

Fix integer comparison on multiple maintain executions by batch

**AWE v3.0 (Generated on 15/09/2015  - Finished on 16/09/2015 )**

New theme for TUCAN project

**AWE v3.0 (Generated on 15/09/2015  - Finished on 16/09/2015 )**

Display error log traces from Maintain executions

**AWE v3.0 - AWE Screen Engine (Generated on 21/11/2012  - Finished on 16/09/2015 )**

Augment tag by adding it server-action and target-action attributes

This can be useful to write dynamic texts with i18n inside a window. Review also the info class, because this functionality is already implemented on that class, and perhaps this functionality can be moved to tag class and be inherited by all children classes, including info class.

**AWE v3.0 - Documentation (Generated on 16/09/2015  - Finished on 16/09/2015 )**

Possible error in the AWE wiki documentation

There is an error in the "Introduction" section of the "basic-developer-guide" document at the AWE wiki. The word "and" at the end of the last phrase lacks the "d" letter. The complete sentence:

AWE also allows the developer to design application resources, such as database queries and actions (insert, update and delete), JMS queues call and launches, email sending, report generation, batch launching and any other action by calling external services developed in Java an C.


**AWE v3.0 (Generated on 14/09/2015  - Finished on 17/09/2015 )**

Generate new bug fixing

## **AWE v3.0.316 (Generated on 09/09/2015)**

**AWE v3.0 - AWE Widgets (Generated on 18/08/2015  - Finished on 18/08/2015 )**

Migrate the 'progress' widget which shows a progress bar

**AWE v3.0 (Generated on 19/08/2015  - Finished on 19/08/2015 )**

When printing a screen, an error is shown if we select "DOC" format
PDF and EXCEL are generated ok but the following error is shown when selecting "DOC" format:

com.almis.awe.core.exception.AWException: There has been an error calling the method

at com.almis.awe.core.services.data.service.ServiceJava.launch(ServiceJava.java:234) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.data.service.Service.launch(Service.java:67) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.ServiceManager.callService(ServiceManager.java:181) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.ServiceController.callService(ServiceController.java:44) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.data.maintain.source.ServiceMaintain.launch(ServiceMaintain.java:70) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.data.maintain.MaintainQuery.launchMaintain(MaintainQuery.java:70) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.data.maintain.Target.launch(Target.java:246) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.MaintainManager.launchMaintain(MaintainManager.java:119) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.MaintainManager.launchMaintainAction(MaintainManager.java:63) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.MaintainManager.generate(MaintainManager.java:49) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.MaintainController.generate(MaintainController.java:39) ~[awe-core-3.0-SNAPSHOT.jar:?]

at sun.reflect.GeneratedMethodAccessor84.invoke(Unknown Source) ~[?:?]

at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[?:1.7.0_40]

at java.lang.reflect.Method.invoke(Method.java:606) ~[?:1.7.0_40]

at com.almis.awe.core.services.data.service.ServiceJava.launch(ServiceJava.java:227) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.data.service.Service.launch(Service.java:67) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.ServiceManager.callService(ServiceManager.java:181) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.ServiceController.callService(ServiceController.java:44) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.ActionManager.launch(ActionManager.java:70) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.ActionController.launch(ActionController.java:39) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.threads.RequestThread.run(RequestThread.java:77) [awe-core-3.0-SNAPSHOT.jar:?]

Caused by: java.lang.reflect.InvocationTargetException
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[?:1.7.0_40]
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57) ~[?:1.7.0_40]

at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[?:1.7.0_40]

at java.lang.reflect.Method.invoke(Method.java:606) ~[?:1.7.0_40]

at com.almis.awe.core.services.data.service.ServiceJava.launch(ServiceJava.java:227) ~[awe-core-3.0-SNAPSHOT.jar:?]
... 20 more

Caused by: java.lang.IllegalArgumentException: No enum constant com.almis.ade.enums.DocumentTypeEnum.RTF

at java.lang.Enum.valueOf(Enum.java:236) ~[?:1.7.0_40]

at com.almis.ade.enums.DocumentTypeEnum.valueOf(DocumentTypeEnum.java:3) ~[ade-core-1.0.4.jar:?]

at com.almis.ade.generation.ReportGeneration.verifyPrintingFormats(ReportGeneration.java:98) ~[ade-core-1.0.4.jar:?]

at com.almis.ade.generation.ReportGeneration.generateDocument(ReportGeneration.java:84) ~[ade-core-1.0.4.jar:?]

at com.almis.ade.manager.AdeManager.generateDocument(AdeManager.java:73) ~[ade-core-1.0.4.jar:?]

at com.almis.ade.controller.AdeController.generateDocument(AdeController.java:47) ~[ade-core-1.0.4.jar:?]

at com.almis.awe.core.services.manager.DocumentManager.generateScreenPrint(DocumentManager.java:151) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.DocumentController.printScreenWithOptions(DocumentController.java:48) ~[awe-core-3.0-SNAPSHOT.jar:?]

at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[?:1.7.0_40]

at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57) ~[?:1.7.0_40]

at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[?:1.7.0_40]

at java.lang.reflect.Method.invoke(Method.java:606) ~[?:1.7.0_40]

at com.almis.awe.core.services.data.service.ServiceJava.launch(ServiceJava.java:227) ~[awe-core-3.0-SNAPSHOT.jar:?]
... 20 more

**AWE v3.0 (Generated on 20/08/2015  - Finished on 20/08/2015 )**

The styles are not applied when printing a screen

Total and subtotal styles and other ones that have a background color are not applied.


**AWE v3.0 (Generated on 21/08/2015  - Finished on 21/08/2015 )**

DocumentManager: Remove the queries related with "cst" table
This table is from ALU so it shouldn't be executed in AWE

When ALU gets this task, add the following in Queries.xml file:

<query id="CstLst" distinct="true" cacheable="true" public="true">
<table id="cst" />
<field id="ide" alias="Ide" />
<field id="val" alias="IntVal" />
<field id="dat" alias="DatVal" />
<field id="pas" alias="PasVal" />
</query>

**AWE v3.0 - AWE Widgets (Generated on 24/08/2015  - Finished on 24/08/2015 )**

Modify pivotTable directive to remove column id from datasource

**AWE v3.0 - AWE Data Engine (Generated on 25/08/2015  - Finished on 25/08/2015 )**

Fix query get attribute list in Screen config window
- Fix java service getElementList on widows with multiple includes
- Change the criteria type of attribute list to suggest


**AWE v3.0 (Generated on 26/08/2015  - Finished on 26/08/2015 )**

Where clause is not correctly generated in some cases

For example, when we have a multiple delete maintain with "STRINGN" type variables, the sentences that are executed are wrong


**AWE v3.0 - AWE Data Engine (Generated on 26/08/2015  - Finished on 26/08/2015 )**

Error handler AweException in launch java services

**AWE v3.0 (Generated on 19/08/2015  - Finished on 31/08/2015 )**

Cancel launched request when browsing windows

When there is request launched in a window and it is not finished but the user wants to change window, this request is waited to finish and only then the action of change the window is done. If it happens cancel the unfinished request and change window intermediately.

**AWE v3.0 - AWE Data Engine (Generated on 28/08/2015  - Finished on 31/08/2015 )**

Create variable type LONG for queries

**AWE v3.0 - AWE Widgets (Generated on 01/09/2015  - Finished on 01/09/2015 )**

Date type component can be modified even when it is readonly

If we click in the calendar icon the calendar is shown and a date can be selected

**AWE v3.0 - AWE Widgets (Generated on 02/09/2015  - Finished on 02/09/2015 )**

Update Highchart library to last version

- Add boost module for loading large data series
- Limit render chart when number point of serie is more than 1 million


**AWE v3.0 (Generated on 02/09/2015  - Finished on 02/09/2015 )**

Insert multiple error

This occurs when there are variables of type list and those which are not of type list, exactly when the length of a list variable is 0.


**AWE v3.0 (Generated on 31/08/2015  - Finished on 03/09/2015 )**

Use the same session for a browser instead of a session by tab

When a user logs in the application if he access to the app using another tab of the browser, another login is demanded in the new tab. Use the same session for the whole browser this way it is not needed to login again when opening tabs in the browser.

**AWE v3.0 - AWE Services (Generated on 31/08/2015  - Finished on 03/09/2015 )**

Allow the services to be launched in more phases of the application than the actual ones (start/end)

In services.xml change these attributes:
launch-at-start="true" to launch-phase="APPLICATION_START"
launch-at-end="true" to launch-phase="APPLICATION_END"

**AWE v3.0 (Generated on 02/09/2015  - Finished on 03/09/2015 )**

Integrate awe-developer into awe

- Delete awe-developer war proyect
- Create a jar with java classes and add web resources to awe.

To use this tool, the following is necessary

1.- Ensure that your project has dependency to awe-developer (check awe-developer version) in {proyect}-web pom.xml .

<dependency>
<groupId>com.almis.awe</groupId>
<artifactId>awe-developer</artifactId>
<version>3.0-SNAPSHOT</version>
</dependency>

2.- Put a link to this window some where in your project menu public.xml or private.xml.

Example:

<option name="developer" label="MENU_DEVELOPER" icon="paint-brush">
<option name="local-manager" label="MENU_LANGUAGES" screen="local-manager" icon="language"/>
</option>

3.-If the project goes to production, apply this script to not show the developer window.

INSERT INTO AweScrRes(IdeAweScrRes, IdePro, IdeOpe, IdeMod, Opt, AccMod, Act) VALUES (1112, null, null, null, 'developer', 'R', 1)

- INFO -> https://wiki.almis.com/awe-team/awe/wikis/literal-manager

**AWE v3.0 - AWE Widgets (Generated on 02/09/2015  - Finished on 04/09/2015 )**

Add new server actions add-chart-series,  remove-chart-series and replace-chart-series for dynamic charts

**AWE v3.0 - AWE Widgets (Generated on 03/09/2015  - Finished on 07/09/2015 )**

Component of "radio button" type can't be initialised with data recovered in a target

**AWE v3.0 - AWE Widgets (Generated on 16/10/2013  - Finished on 07/09/2015 )**

When you log in Windows, a special message is showed when you enter the password if the capital letters are active.

Is it possible to do some similar thing in AWE?

**AWE v3.0 - AWE Developer Tools (Generated on 03/09/2015  - Finished on 08/09/2015 )**

Create a way to set local directory for awe-developer

Until now, local file directory was directly in aplication.prpperties. It`s recommendable to put this path in general way.


**AWE v3.0 (Generated on 08/09/2015  - Finished on 09/09/2015 )**

Get the last bug fixing of ADE 1.0

**AWE v3.0 (Generated on 08/09/2015  - Finished on 09/09/2015 )**

Generate new bug fixing

## **AWE v3.0.315 (Generated on 17/08/2015)**

**AWE v3.0 - AWE Widgets (Generated on 08/07/2015  - Finished on 08/07/2015 )**

Wait until synchronized actions are finished until launching async tasks within a button

**AWE v3.0 (Generated on 13/07/2015  - Finished on 13/07/2015 )**

Modify column "Value" of ScrCnf screen. Set max="0"

**AWE v3.0 - AWE Configuration (Generated on 13/07/2015  - Finished on 13/07/2015 )**

Add attribute max in xsd of column element

**AWE v3.0 - AWE Widgets (Generated on 14/07/2015  - Finished on 14/07/2015 )**

Add shared attribute in chart-tooltip

Used to share the tooltip for multiple series in chart

**AWE v3.0 (Generated on 14/07/2015  - Finished on 16/07/2015 )**

Allow setting a value to a criterion from an action.

**AWE v3.0 - AWE Widgets (Generated on 16/07/2015  - Finished on 20/07/2015 )**

Improve performance in editable grids

Editable grids with a lot of components are very slow. Try to improve the performance.

**AWE v3.0 - AWE AngularJS engine (Generated on 22/07/2015  - Finished on 23/07/2015 )**

Delete internal value

Delete internal value when not exist.

**AWE v3.0 (Generated on 07/07/2015  - Finished on 23/07/2015 )**

Add "separator" style

After adding the style, check if it works when printing the screen

When FMB gets this task, remove the following code from fmb.less file:

.ui-jqgrid tr td.separator,

.ui-jqgrid tr th.separator

{

border-right-color: #DDDDDD;
border-style:solid;
border-right-width: 6px;
}

**AWE v3.0 - AWE Screen Engine (Generated on 22/07/2015  - Finished on 23/07/2015 )**

Window with subwindows: sometimes the title is not shown in the subwindows.

**AWE v3.0 (Generated on 22/07/2015  - Finished on 23/07/2015 )**

Error generating PDF in some screens

Printing the following screens do not work:

In "Accounting" --> "Account viewing":

- Accounting statements by account
- Journal report
- Trial balance


**AWE v3.0 - AWE Widgets (Generated on 23/07/2015  - Finished on 24/07/2015 )**

Allow loading a full query output inside a grid and do sort and pagination locally.

It is very useful for big datasets that need to be updated and stored all at once


**AWE v3.0 (Generated on 09/07/2015  - Finished on 24/07/2015 )**

"text-view" component: local is not translated when its value is loaded from a dependency.

If you want to set a value to a "text-view" component, composed by a local and a criterion value, the local is not translated or expanded.

**AWE v3.0 (Generated on 08/07/2015  - Finished on 28/07/2015 )**

"onunload" attribute does not work

The "onload" works ok but if we set a maintain to be executed in "onunload" attribute, nothing is executed when exiting the screen


**AWE v3.0 - AWE Widgets (Generated on 21/07/2015  - Finished on 29/07/2015 )**

Create a new column component 'dialog' which opens a dialog and store the model of the contents



**AWE v3.0 - AWE Email Engine (Generated on 31/07/2015  - Finished on 31/07/2015 )**

Allow to set the email server port in AWE email engine

Create a new property (mail.port) in email.properties file to set email server port

mail.port=${mail.${mail.server}.port}

**AWE v3.0 (Generated on 03/08/2015  - Finished on 03/08/2015 )**

Websphere datasource from InitialContext

**AWE v3.0 - AWE Data Engine (Generated on 03/08/2015  - Finished on 03/08/2015 )**

Create new module for use memory database HSQL

**AWE v3.0 (Generated on 03/08/2015  - Finished on 03/08/2015 )**

Do not paginate results from menu restriction's query

Disable pagination from results obtained by query of menu restrictions

**AWE v3.0 - AWE Developer Tools (Generated on 10/07/2015  - Finished on 04/08/2015 )**

Literal manager screen

Create, update and delete literal from a project with this screen

**AWE v3.0 - AWE Widgets (Generated on 04/08/2015  - Finished on 04/08/2015 )**

Change grid for allow setting title attribute with a compound element

**AWE v3.0 - AWE Screen Engine (Generated on 24/07/2015  - Finished on 04/08/2015 )**

Screen configuration: changing the "optional" attribute of a field.

When you change the "optional" attribute of a field, using the screen configuration, it seems that it is not taken into account, when the window is opened.

**AWE v3.0 - AWE Screen Engine (Generated on 20/07/2015  - Finished on 05/08/2015 )**

Give a way to back to the initial state of a window from an action.

The initial state is: initial values of the fields, initial characteristics of the fields (required, optional, ...), etc...

**AWE v3.0 - AWE Widgets (Generated on 05/08/2015  - Finished on 05/08/2015 )**

Possible bug when displaying chart axes' labels.

A possible bug might exist when displaying labels of the charts axes. Instead of showing the given values, other values set as default seem to be drawn. For example:

<chart type="column" style="expand" id="ChrValCmpMnt" label="" theme="blue" max="0" zoom-type="xAxis">
<x-axis label="SCREEN_TEXT_CVA_OP_ID" type="category"/>
...
</chart>

The expected outcome should be to display the value of the label "SCREEN_TEXT_CVA_OP_ID", but a text that says "values" is showed instead.

**AWE v3.0 (Generated on 27/07/2015  - Finished on 05/08/2015 )**

Don't show the border in all the menu options

There are some themes that show a border for each menu option. The border has to be added only if there is a menu option defined as separator

**AWE v3.0 - AWE Widgets (Generated on 03/08/2015  - Finished on 05/08/2015 )**

Allow adding columns dynamically in grids

**AWE v3.0 - AWE Widgets (Generated on 05/08/2015  - Finished on 06/08/2015 )**

Allow managing chart zoom with dependencies

**AWE v3.0 - AWE Widgets (Generated on 05/08/2015  - Finished on 06/08/2015 )**

Store chart events like click, contextmenu, etc

**AWE v3.0 - AWE Screen Engine (Generated on 10/08/2015  - Finished on 10/08/2015 )**

New action replace-columns

**AWE v3.0 - AWE Email Engine (Generated on 11/08/2015  - Finished on 11/08/2015 )**

Add getting mail session by jndi

**AWE v3.0 (Generated on 27/07/2015  - Finished on 11/08/2015 )**

The separator is not shown for some themes

If we define a menu option as a "separator" no separator is shown (it has been tested in "sea" theme)

**AWE v3.0 - AWE Widgets (Generated on 12/08/2015  - Finished on 12/08/2015 )**

Show right error when a menu option hasn´t screen and the user do click on it.

**AWE v3.0 - AWE Data Engine (Generated on 28/07/2015  - Finished on 13/08/2015 )**

Add the possibility to take into account "having" clause in queries.

**AWE v3.0 - AWE Maintain Engine (Generated on 17/08/2015  - Finished on 17/08/2015 )**

Correct trace shown when a "DOUBLE" type variable is defined in a maintain to insert data in database,

When a "DOUBLE" variable type is defined in a maintain, in the trace shown in the JAVA log it is printed between quotes. A double variable type should not have quotes.

## **AWE v3.0.314 (Generated on 02/07/2015)**

**AWE v3.0 - AWE Developer Tools (Generated on 18/05/2015  - Finished on 29/05/2015 )**

Litelar manager protype

Prototype to to search literals in memory

**AWE v3.0 (Generated on 27/05/2015  - Finished on 29/05/2015 )**

Generate a new bug fixing

**AWE v3.0 - AWE Configuration (Generated on 01/06/2015  - Finished on 01/06/2015 )**

Add the Euskera local files

**AWE v3.0 - AWE File Engine (Generated on 01/06/2015  - Finished on 01/06/2015 )**

Add a method in AWE File API to retrieve the uploaded files

**AWE v3.0 - AWE Configuration (Generated on 02/06/2015  - Finished on 02/06/2015 )**

Review the Euskera translations in plugin functions

**AWE v3.0 - AWE Developer Tools (Generated on 01/06/2015  - Finished on 03/06/2015 )**

Create component Markdonw editor

Markdown editor to generate rich text

**AWE v3.0 - AWE Widgets (Generated on 04/06/2015  - Finished on 04/06/2015 )**

Create an action to set a component as loading
start-load or something similar

**AWE v3.0 - AWE Developer Tools (Generated on 03/06/2015  - Finished on 04/06/2015 )**

New, update, delete of literals in memory

Develop insertion, modification and remove of literals in memory

**AWE v3.0 - AWE Services (Generated on 04/06/2015  - Finished on 04/06/2015 )**

Sending a single row to a ServiceJava parameter defined as list="true" causes error

**AWE v3.0 - AWE Developer Tools (Generated on 09/06/2015  - Finished on 05/06/2015 )**

Create AWE Developer module and require from other project

Generate AWE developer module to work like a layer over awe and use it in third-party project

**AWE v3.0 - AWE Widgets (Generated on 09/06/2015  - Finished on 11/06/2015 )**

Create a new action to allow downloading files with a specific server-action

- Created a new client.-action: server-download
- Created a new server-action: get-file-maintain

See sample at:
https://wiki.almis.com/awe-team/awe/wikis/actions#download-a-file-stored-somewhere

**AWE v3.0 - AWE Widgets (Generated on 08/06/2015  - Finished on 11/06/2015 )**

Create a new component to show text

Generated a new criterion: text-view. 
See https://wiki.almis.com/awe-team/awe/wikis/criteria#text-view-criterion
for more information:

**AWE v3.0 - AWE Widgets (Generated on 05/06/2015  - Finished on 11/06/2015 )**

When trying to set a "unit label" for a suggest component it does not work

It seems it only works for "numeric" components

**AWE v3.0 - AWE Data Engine (Generated on 17/06/2015  - Finished on 17/06/2015 )**

Add max attribute to criteria for initial loading action by queries

Add max attribute to criteria for initial loading action by queries

**AWE v3.0 - Generic Screens (Generated on 17/06/2015  - Finished on 17/06/2015 )**

New green theme for charts in AWE

New green theme for charts in AWE

**AWE v3.0 - AWE Widgets (Generated on 17/06/2015  - Finished on 17/06/2015 )**

Fix javascript and css files base path to allow loading from websphere

Replace in scripts.xml file the following attributes:

base_js="../../XXXX" to base_js="/XXXX" (remove ../..)

base_css="../../XXXX" to base_css="/XXXX" (remove ../..)

base_local="../../XXXX" to base_local="/XXXX" (remove ../..)

**AWE v3.0 (Generated on 18/06/2015  - Finished on 18/06/2015 )**

New RDB date transformers

**AWE v3.0 - AWE Widgets (Generated on 15/06/2015  - Finished on 19/06/2015 )**

Create a new component using pivotTable plugin
https://github.com/nicolaskruchten/pivottable


**AWE v3.0 - AWE Widgets (Generated on 19/06/2015  - Finished on 19/06/2015 )**

Target reset doesn't work right

**AWE v3.0 (Generated on 19/06/2015  - Finished on 19/06/2015 )**

Deep merge of axis objects in Charts

**AWE v3.0 (Generated on 18/06/2015  - Finished on 19/06/2015 )**

Change AWE engine to JDK 1.6 for compatibility purposes

**AWE v3.0 - AWE Data Engine (Generated on 19/06/2015  - Finished on 19/06/2015 )**

Generalize addColumn method for Datalist

Generalize addColumn method for Datalist

**AWE v2.2 - AWE Data Engine (Generated on 23/06/2015  - Finished on 23/06/2015 )**

Update requests management to treat them concurrently

When in a window several asynchronous requests are launched, in the server side they wait one another to finish. Do this treatments concurrently.

**AWE v2.2 (Generated on 23/06/2015  - Finished on 24/06/2015 )**

Generate new bug fixing of AWE 2.2

**AWE v3.0 - AWE Data Engine (Generated on 25/06/2015  - Finished on 25/06/2015 )**

Add field id automatically in java services

**AWE v3.0 - AWE Document Engine (Generated on 25/06/2015  - Finished on 25/06/2015 )**

Store the generated reports in "rep" directory

Nowadays, it is only storing the document in a temporal directory that is used for downloading the document, but it should also be stored in "rep" directory

Take into account specific configuration of "rep" and "rep_his" directories (some projects were using "APP_HOME" variable which was defined in AWE but this variable does not exist any more)

**AWE v3.0 - AWE AngularJS engine (Generated on 25/06/2015  - Finished on 30/06/2015 )**

Get parameters type "list"

When the parameter type is "list", call the "getVariableValue" function for each value, so that data is sent to the agent in the correct format.

**AWE v3.0 - AWE Data Engine (Generated on 30/06/2015  - Finished on 30/06/2015 )**

If a variables does not exist it is sent as NULL and there are a lot of webservices that fail

In previous versions the value was sent as ""

**AWE v3.0 (Generated on 02/07/2015  - Finished on 02/07/2015 )**

Get the last bug fixing of ADE 1.0

**AWE v3.0 (Generated on 02/07/2015  - Finished on 02/07/2015 )**

Generate a new bug fixing of AWE 3.0

## **AWE v3.0.309 (Generated on 08/05/2015)**

**AWE v3.0 (Generated on 24/04/2015  - Finished on 24/04/2015 )**

Change the structure of the schema files

It has to be modified in order to solve problems when including awe schema files from other projects. Consider the following:

- The reference to the schema files has to be modified in all the xml files.
- Change also the migration script to set the correct path to the schema files.

**AWE v3.0 (Generated on 12/05/2015  - Finished on 28/04/2015 )**

Aplications labels are not changed when the languaje is spanish,

**AWE v3.0 - AWE Widgets (Generated on 30/04/2015  - Finished on 30/04/2015 )**

Changing to Spanish locals doesn't retrieve Spanish locals

**AWE v3.0 - AWE Widgets (Generated on 24/04/2015  - Finished on 30/04/2015 )**

Selector which are not optional are not initialised correctly

When the screen is loaded, if the selector is not optional and if no value is assigned for the criterion, it should take the first value but it does not take any value and the criterion is empty.

**AWE v3.0 - AWE Widgets (Generated on 30/04/2015  - Finished on 30/04/2015 )**

Initial values in the screens.

If there are criteria in the screen that are initialized by a target in screen element, if the restore action is launched, the values of the cirterias are missing, (they are shown in the window, but they have not any value).

E.g the CerDeg1 and CerDeg2 ciriterias have a value in the window, but the executed maintain proces is with 'null':

UPDATE CvaCalCfg SET Als = 'fittbalmsqs08', ProRev = 'FO', ProMkt = 'FO', Sim = 2000, CllLag = 100, SimSed = 0, CerDeg1 = null, CerDeg2 = null, Dfl = 1 WHERE ((Dfl = 1))

**AWE v3.0 - AWE Maintain Engine (Generated on 04/05/2015  - Finished on 04/05/2015 )**

Maintain operations through editable grids may fail when sending multiple rows
It seems that maintain process of multiple lines sent by an editable grid fails if multiple rows are sent. The cause may be the check of the variable array size.


**AWE v3.0 (Generated on 30/04/2015  - Finished on 04/05/2015 )**

Printing a screen fails when doing it from web

Check what happens because even AWE screens fail when trying to print

 - AWE v3.0 (Generated on 29/04/2015  - Finished on 04/05/2015 )
Row selection is lost when autorefreshing a grid
If we have a row selected in a grid and the grid is autorefreshed, the row is shown as not selected

**AWE v3.0 (Generated on 29/04/2015  - Finished on 05/05/2015 )**

There are some themes that are missing in applications

A script must be applied in order to add all the missing themes in "AweThm" table

**AWE v3.0 - AWE Screen Engine (Generated on 30/04/2015  - Finished on 05/05/2015 )**

Create the event 'validate-selected-row' for the dependency elements

Develop the event 'validate-selected-row' to be able to implement dependencies based on the validation of each line.

**AWE v3.0 (Generated on 05/05/2015  - Finished on 05/05/2015 )**

When a search action is pressed to show data in the matrix, the select statement is executed twice.

**AWE v3.0 (Generated on 23/04/2015  - Finished on 05/05/2015 )**

If we have two includes to the same screen the validation does not fail

Add a rule in the schema files in order to show an error when this happens

**AWE v3.0 - AWE Configuration (Generated on 05/05/2015  - Finished on 05/05/2015 )**

Change the top loading bar color depending on the theme color

**AWE v3.0 (Generated on 15/04/2015  - Finished on 05/05/2015 )**

Gestionar el add-class y remove-class

Para gestionar la visualización de contenido en una ventana en función de en que pestaña nos encontramos.

Now the classes are defined on target-action instead of specific-values

**AWE v2.2 (Generated on 04/05/2015  - Finished on 05/05/2015 )**

Error when printing the following screen: Risk--> stress testing visualization
com.almis.awe.core.exception.AWException: Maintain operation -null- has not been defined

at com.almis.awe.core.services.manager.MaintainManager.launchMaintain(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.manager.MaintainManager.launchMaintainAction(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.manager.MaintainManager.generate(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.controller.MaintainController.generate(Unknown Source) ~[awe-core.jar:?]

at sun.reflect.GeneratedMethodAccessor48.invoke(Unknown Source) ~[?:?]

at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[?:1.7.0_40]

at java.lang.reflect.Method.invoke(Method.java:606) ~[?:1.7.0_40]

at com.almis.awe.core.services.data.service.ServiceJava.launch(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.data.service.Service.launch(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.manager.ServiceManager.callService(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.controller.ServiceController.callService(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.manager.ActionManager.launch(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.services.controller.ActionController.launch(Unknown Source) ~[awe-core.jar:?]

at com.almis.awe.core.threads.RequestThread.run(Unknown Source) [awe-core.jar:?]

**AWE v3.0 (Generated on 29/04/2015  - Finished on 06/05/2015 )**

It is not clear if a row is selected or not

When we select a row in a grid, the background colour of the row is not dark enough and it is not clear if the row is selected

**AWE v3.0 (Generated on 05/05/2015  - Finished on 06/05/2015 )**

Review the migration script

It seems that some rules that should be working are not working and the script is not replacing the regular expressions

**AWE v3.0 (Generated on 05/05/2015  - Finished on 06/05/2015 )**

Create a new component (split panel) where it is possible to agrupate other components, and to scroll on the vertical separator line.

Created new component: resizable

See
https://wiki.almis.com/awe-team/awe/wikis/resizable
for more information

**AWE v3.0 (Generated on 06/05/2015  - Finished on 07/05/2015 )**

Conversion script: Does not work for next items:

1- 'format' property must be changed by 'validation'

2- 'numberFormat' property must be changed by 'number-format'

3- The '_' of distinct properties is not replaced by '-'. e.g: group_header --> group-header, criteria_value --> criteria-value, dependency_element --> dependency-element, set_required --> set-required, set_optional --> set-optional

4- If there is a dependency defined depending on a grid row, the 'row-id' target must be replaced by 'row'

**AWE v3.0 (Generated on 06/05/2015  - Finished on 07/05/2015 )**

Conversion script: does not convert correctly float type columns.

For float type column, the type="float" property must be changed by align="right", but it does not work.

For string and code types columns, it works changing align="left" and align="center" respectively.

**AWE v3.0 - AWE Email Engine (Generated on 07/05/2015  - Finished on 07/05/2015 )**

Error email engine

There is an error sending email from Awe email engine

**AWE v3.0 (Generated on 08/05/2015  - Finished on 08/05/2015 )**

There are some elements that the migration script does not modify correctly

- "label" and "printable" attributes are not allowed in "grid" component
- In some cases "name" attribute is not substituted by "id" attribute in buttons
- Substitute "format" attribute by validation
- "specific" and "destination" attributes must not appear in "button-action" element
- "variable" and "style" attributes must not appear in tab component
- There are a lot of values for dependencies, components and some other elements where "_" is not substituted by "-"


**AWE v3.0 (Generated on 18/03/2015  - Finished on 08/05/2015 )**

Error in the conversion script, with send-type = "json" text.

Once the conversion script is applied, the text is replaced by send-type = on ", and it is not correct.

**AWE v3.0 - AWE Screen Engine (Generated on 08/05/2015  - Finished on 08/05/2015 )**

"excel" value is not allowed in "printable" attribute

This is used to print columns in "excel" format but the schema file does not allow this value and screens having this value can't be validated

**AWE v3.0 (Generated on 07/05/2015  - Finished on 08/05/2015 )**

Generate a new bug fixing of AWE 3.0

7. AWE v3.0.310 (Generated on 08/05/2015)
8. AWE v3.0.311 (Generated on 11/05/2015)
9. AWE v3.0.312 (Generated on 28/05/2015)

**AWE v3.0 - AWE Widgets (Generated on 06/05/2015  - Finished on 11/05/2015 )**

Multiple issues on AWE

- Numeric parameters are not sent when value is 0
- IN clauses don't work when an array with one value is sent
- Performance issues with multiple column grids
- Change print options select-multiple to suggest


**AWE v3.0 (Generated on 24/04/2015  - Finished on 14/05/2015 )**

Allow dependencies in "info" component

Nowadays it is not possible to update the value of an info using dependencies and it is needed in some cases

Info element must have id attribute in xml

Ex: <info id="Dab" icon="database" unit="3" style="nav-icon-btn-success">

**AWE v3.0 - AWE Screen Engine (Generated on 13/05/2015  - Finished on 14/05/2015 )**

Using  BUTTON_BACK (type="back") to go to the previous window.

If the previous window has any preselected data on criteria and any data in the matrix, these data must be maintained when the
user goes to the previous window. Nowadays, the previous window is reset, and the user must filter again the preselected data.

Think in a property to indicate that the window data must be maintained.

**AWE v3.0 (Generated on 15/04/2015  - Finished on 14/05/2015 )**

When launching "reset" action, the model is not informed with the change and the dependencies are not launched

**AWE v3.0 (Generated on 13/05/2015  - Finished on 14/05/2015 )**

Send "component" variable

In previous versions this variable was sent and was very useful

**AWE v3.0 (Generated on 08/05/2015  - Finished on 15/05/2015 )**

Sometimes graphics are not printed.

If there is a window object where a matrix and a graphic exist, if the shown data are printed, the graphic is missing.

There is a window like this in the Fmb Cva module (CVA/DVA viewing\ CVA adjustment)

**AWE v3.0 - AWE Data Engine (Generated on 18/05/2015  - Finished on 18/05/2015 )**

Create a generic transformer for dates in queries and a transformer from RDB format

**AWE v3.0 - Generic Screens (Generated on 18/05/2015  - Finished on 18/05/2015 )**

Fix home_vertical template

**AWE v3.0 - AWE Widgets (Generated on 18/05/2015  - Finished on 18/05/2015 )**

Datepicker filter by month

Give the possibility to filter by month in date criteria

**AWE v3.0 - AWE Widgets (Generated on 18/05/2015  - Finished on 19/05/2015 )**

Problems launching a dependency that copies the value of a cell in another one.

When we want to copy the value of a cell A in another cell B, if there is a previous value in the cell A, first time we insert a new value, it is not copied to B cell, and previous value is restored. After the second try, the value is copied correctly.

**AWE v3.0 - AWE Widgets (Generated on 19/05/2015  - Finished on 19/05/2015 )**

After clicking in a reset button the total rows of a matrix is not reset.

**AWE v3.0 - AWE Widgets (Generated on 20/05/2015  - Finished on 20/05/2015 )**

Allow generating public menus in AWE

Since AWE 3.0 version, there is no possibility of generating a public menu in AWE. Develop a way to create them.

In public.xml replace context="screen/public" by context="screen"

In private.xml replace context="screen/home" by context="screen/private/home"

**AWE v3.0 - AWE Data Engine (Generated on 21/05/2015  - Finished on 21/05/2015 )**

Error when checking if variable is optional

**AWE v3.0 (Generated on 21/05/2015  - Finished on 21/05/2015 )**

Fix parsing error in DateUtil

Check empty value after parsing one date

**AWE v3.0 - AWE Document Engine (Generated on 21/05/2015  - Finished on 21/05/2015 )**

Limit the validation of the screen 'PrnOpt' to the parameters of the own screen

The validation of the printing screen (PrnOpt.xml) affects not only the parameters of the dialog, but the screen trying to be printed. This can cause several problems in some use cases. The validation of the dialog must get enclosed to the own dialog parameters that are necessary.

**AWE v3.0 (Generated on 21/05/2015  - Finished on 21/05/2015 )**

When launching a reset action, checkbox type components value is NULL
It should be 0

**AWE v3.0 - AWE Data Engine (Generated on 22/05/2015  - Finished on 22/05/2015 )**

Change methods of DataManager

El método prepareQuery de DataManager pasa a tener un atributo boolean más. Por defecto, añadir valor boolean a la llamada. En cualquier caso, no se debe utilizar métodos de clases Manager. No está en el API.

**AWE v3.0 (Generated on 22/05/2015  - Finished on 22/05/2015 )**

Some messages does not work as supposed to

Wrong messages should be like errors, instead of warnings

The message type attribute now is sent as 'type' instead of 'clase'

**AWE v3.0 (Generated on 25/05/2015  - Finished on 25/05/2015 )**

"formule" dependency type is not checked and/or launched for a cell of a matrix.

**AWE v3.0 (Generated on 21/05/2015  - Finished on 25/05/2015 )**

Screen validation fails if "control-confirm-message" action is used

This action exists in Actions.xml file

**AWE v3.0 - AWE Data Engine (Generated on 25/05/2015  - Finished on 25/05/2015 )**

New function ABS to SQL queries

**AWE v3.0 (Generated on 21/05/2015  - Finished on 25/05/2015 )**

Menu options my module are not working correctly

If we have two menu options pointing to the same screen but if each one corresponds to a different module, when checking the menu option it finds it by the screen name and it should find it by the menu option name.

**AWE v3.0 - AWE Widgets (Generated on 22/05/2015  - Finished on 25/05/2015 )**

Dependencies information shown in the developer console:

Add information that identifies checking of each dependency on the developer console. Now, you have to enter in the detail of each dependency checking to find out which dependency is executed.

**AWE v3.0 - AWE Data Engine (Generated on 25/05/2015  - Finished on 25/05/2015 )**

Change date format in web services

The new date format is yyyy-MM-dd

Important: The date format of data beetween AWE and ALU has changed. Check your services!!

**AWE v3.0 - AWE Data Engine (Generated on 26/05/2015  - Finished on 26/05/2015 )**

Sorted queries with max page and max elements per page

**AWE v3.0 (Generated on 26/05/2015  - Finished on 26/05/2015 )**

Parameters of list type are not correctly passed to web services of maintain type.

In tomcat traces, we can see that the parameter has one or more values. But in the web services log, we can see that the number of elements of parameter is passed as "0", so no values are passed.

**AWE v3.0 - AWE Document Engine (Generated on 28/05/2015  - Finished on 28/05/2015 )**

Move "printSpecificReport" to AWE

As it does specific web print actions, it should exist in AWE and not in ADE

When FMB gets this task, uncomment all the commented calls to printSpecificReport

**AWE v3.0 - AWE Data Engine (Generated on 28/05/2015  - Finished on 28/05/2015 )**

Remove the 'reset' action when a data action has failed

**AWE v3.0 (Generated on 27/05/2015  - Finished on 28/05/2015 )**

Get the last bug fixing of ADE 1.0

## **AWE v3.0.308 (Generated on 23/04/2015)**

**AWE v3.0 - AWE Data Engine (Generated on 22/04/2015  - Finished on 22/04/2015 )**

"list" type variables are not correctly passed to webservices

The values are passed as a list and must be passed one by one together with the number of values

**AWE v3.0 - AWE Configuration (Generated on 22/04/2015  - Finished on 22/04/2015 )**

Screen configuration does not work with default values

For instance, a default value is configured for a criterion but when the screen is loaded the criterion has no value. It seems the configuration is correctly loadoed in the singleton but then it is not applied when loading the screen

**AWE v3.0 - AWE Widgets (Generated on 22/04/2015  - Finished on 22/04/2015 )**

suggest-multiple criterion type does not work correctly

In some cases, if we select a value and go to select a second one, the first selection is removed from the criterion

**AWE v3.0 (Generated on 15/04/2015  - Finished on 22/04/2015 )**

When a click "event" happens it seems it is not removed from the event stack

**AWE v3.0 - AWE Data Engine (Generated on 22/04/2015  - Finished on 22/04/2015 )**

Fix suggest element of screen in ScrCnf screen

**AWE v3.0 - AWE Widgets (Generated on 15/04/2015  - Finished on 22/04/2015 )**

The action "save-row" is not working ok in some cases

If no rows are being edited when the action is launched, it shows a javascript error:

TypeError: Cannot read property '0' of null

at Scope.scope.saveRow (?serverAction=full-screen-js:154641)

at Object.GridEvents.onSaveRow (?serverAction=full-screen-js:153452)

at Object.Utilities.resolveAction (?serverAction=full-screen-js:79476)

at ?serverAction=full-screen-js:153360

at Scope.$broadcast (?serverAction=full-screen-js:40506)

at Object.Action.launchAction (?serverAction=full-screen-js:83574)

at ?serverAction=full-screen-js:83587

at ?serverAction=full-screen-js:42009

at completeOutstandingRequest (?serverAction=full-screen-js:30691)

at ?serverAction=full-screen-js:31071

**AWE v3.0 - AWE Configuration (Generated on 17/04/2015  - Finished on 23/04/2015 )**

The menu options by module do not work

If the menu option is a root option it is shown for its corresponding module, but if it is a "son" of another option it doesn't work ok. For instance, if we have two identical options, each one for a module, both options are duplicated

**AWE v3.0 (Generated on 23/04/2015  - Finished on 23/04/2015 )**

Generate a new bug fixing of AWE 3.0

## **AWE v3.0.307 (Generated on 17/04/2015)**

**AWE v3.0 - AWE Data Engine (Generated on 30/03/2015  - Finished on 30/03/2015 )**

Queries "id" attribute is required in schema files

It shouldn't be required because you could have fields that retrieve their value from another query and in these cases it's enough with "query" and "alias" attributes

**AWE v3.0 - AWE Data Engine (Generated on 30/03/2015  - Finished on 31/03/2015 )**

Create a new action data-silent

Create a new action data-silent to update data in the screen without return value

**AWE v3.0 - AWE File Engine (Generated on 13/06/2012  - Finished on 01/04/2015 )**

Add an attribute in file uploader to define the folder where the uploaded files should be stored

The folder should be recovered from GutTrtPth

The attribute could be called 'group' or 'treatment'

**AWE v3.0 (Generated on 01/04/2015  - Finished on 02/04/2015 )**

Modify "services.xsd" schema file

"list" attribute is not allowed in "service-parameter" element but it should be

**AWE v3.0 - AWE Widgets (Generated on 31/03/2015  - Finished on 02/04/2015 )**

"autorefresh" attribute of grid element doesn't work

This should refresh automatically the grid but doesn't work (it was tested in AWE Matrix test screen)

**AWE v3.0 - AWE Screen Engine (Generated on 20/05/2014  - Finished on 02/04/2015 )**

Hide a context-menu when clicking in any part on grid.

Manage properly the selectedRowValue attribute: from the first right-click on internally it keeps as selected row.

**AWE v3.0 - AWE Screen Engine (Generated on 02/04/2015  - Finished on 02/04/2015 )**

Window with static tab container style are not correctly visualised.

**AWE v3.0 - AWE Screen Engine (Generated on 02/04/2015  - Finished on 02/04/2015 )**

Check inside the screen engine if an error is due to a duplicated identifier

Currently it returns an empty screen and no messages

**AWE v3.0 - AWE Data Engine (Generated on 26/03/2015  - Finished on 03/04/2015 )**

Editable grids with suggest type columns that depends on the value of other cell do not work.

If the grid has send-operations="true" attribute, the suggest does not take into account the value of the cell that depends on.

Otherwise, if the selected line is validated, the cell value that depends on it is taken into account in the suggest query. It also works if a new line is added in the grid.

So, correct the suggest execution process for editable send-operations grids where the cell values are taking into account without validate or add lines in the grid.

Now variables finishing in _sel must finish in .selected.
Replace all _sel" occurrences in Queries.xml to .selected"

**AWE v3.0 (Generated on 04/02/2015  - Finished on 06/04/2015 )**

Update documentation about dependencies

There are two kind of dependencies, the ones that are executed in parallel and the depedency-actions, that are executed synchronously. This is not clear enough in AWE documentation

**AWE v3.0 - AWE Data Engine (Generated on 09/04/2015  - Finished on 09/04/2015 )**

Date type components must have "showFutureDates" and "showWeekends'  attributes

**AWE v3.0 - AWE Data Engine (Generated on 09/04/2015  - Finished on 09/04/2015 )**

Select type components. If the select field must be initialized with a returned value of a query

its value is not set in the field.

**AWE v3.0 - AWE Configuration (Generated on 10/04/2015  - Finished on 10/04/2015 )**

The default theme is not loaded correctly in the applications

When setting a value for this property in config.properties file, it is not aplying the correct css style

**AWE v3.0 - AWE Screen Engine (Generated on 05/04/2015  - Finished on 13/04/2015 )**

Update context help to make it work with AWE 3.0

It doesn't work right

**AWE v3.0 - AWE Data Engine (Generated on 13/04/2015  - Finished on 13/04/2015 )**

Actions reset  and restore do not work for charts.

**AWE v3.0 (Generated on 13/04/2015  - Finished on 13/04/2015 )**

Nowadays it is not possible to change the value of a column depending on the value of a field.

The value must be translated.

We want to do something like this: change the column label depending on the value of other field (this is 

necessary to take into account distinct languages)

<column type="float" label="COLUMN_CVA_EXP_DEG1" name="ColCvaExpDeg1" field="ColCvaExpDeg1" charlength="18" sortable="true">
<dependency initial="true" source_type="formule" target_type="label" formule="#[CrtColPotFutExp] [CrtCd1]%#">
<dependency_element id="CrtColPotFutExp"/>
<dependency_element id="CrtCd1"/>
</dependency>
</column>

<tag source="hidden">
<criteria type="hidden" name="CrtColPotFutExp" component="hidden">
<dependency source_type="label" target_type="input" label="COLUMN_CVA_POT_FUT_EXP" initial="true">
<dependency_element id="CrtColPotFutExp" condition="==" value=""/>
</dependency>
</criteria>
</tag>

**AWE v3.0 - AWE Screen Engine (Generated on 14/04/2015  - Finished on 14/04/2015 )**

Make bigger the numbered column in matrix components, because if its value is greater than 99 it shows ."....".

**AWE v3.0 - AWE Data Engine (Generated on 14/04/2015  - Finished on 14/04/2015 )**

Allow filling in different hidden fields values of different fields returned by a single query.

New client action: Update Model

**AWE v3.0 - AWE Data Engine (Generated on 16/04/2015  - Finished on 16/04/2015 )**

Problems when sending data of a grid to a service

If more than one row are selected the data is sent as a json list (For instance: [1,2]) but if only one is selected it is sent as a string (For instance: 1) and crashes when converting to a list:

java.lang.ClassCastException: java.lang.Integer cannot be cast to java.util.ArrayList

**AWE v3.0 (Generated on 13/04/2015  - Finished on 16/04/2015 )**

When tree grid object is used, the aplication get locked if there is no any returned lines in the associated query

**AWE v3.0 (Generated on 16/04/2015  - Finished on 16/04/2015 )**

Dependences are in a loop, if a grid column depends on another column.

If something like this is defined, the application does not response.

<column align="left" label="COLUMN_CVA_CRV_COD" name="Crv" sort-field="Crv" component="suggest" server-action="data" target-action="CvaSchCrv" validation="required" charlength="25" sortable="true">
<!dependency source-type="reset" target-type="input">
<dependency-element id="GrdCvaCrvMai" column="Cty" attribute="selectedRowValue"/>
<dependency-element id="GrdCvaCrvMai" column="Dev" attribute="selectedRowValue"/>
</dependenc>
</column>

**AWE v3.0 (Generated on 17/04/2015  - Finished on 17/04/2015 )**

Generate a new bug fixing of AWE 3.0

## **AWE v3.0.306 (Generated on 30/03/2015)**

**AWE v3.0 - AWE Configuration (Generated on 18/03/2015  - Finished on 25/03/2015 )**

Allow change the path of log files with specific.properties

The current logging framework in AWE doesn't allow change the path of log files with specific.properties. Only configured in the log4j2.properties
1.- You have to remove 2 properties in log4j2.property file:

# Enviroment property
var.glb.env= ${log.app}HOM
var.glb.spf=${env:${var.glb.env}}/${log.app.version}/specific.properties

2.- Change configuration file log4j2.xml. Replace this variable ${sys:logPath} with ${bundle:log4j2:log.path}

**AWE v3.0 - AWE Data Engine (Generated on 26/03/2015  - Finished on 26/03/2015 )**

"set-optional" dependency is not working

It changes the style (green background to white) of the component but not the status.

**AWE v3.0 (Generated on 18/03/2015  - Finished on 26/03/2015 )**

Correcciones en el script de conversión

No sustituye el atributo format="required" por validation="required" y hay que hacer el cabmio a mano

**AWE v3.0 (Generated on 26/03/2015  - Finished on 26/03/2015 )**

When trying to authenticate in the application (using LDAP) an error is shown
The error is:

com.almis.awe.core.exception.AWException: The ldap credentials are invalid

at 
com.almis.awe.core.security.LDAPAuthenticator.getConnection(LDAPAuthenticator.java:124) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.security.LDAPAuthenticator.authenticate(LDAPAuthenticator.java:49) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.AccessManager.checkAccess(AccessManager.java:206) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.AccessManager.login(AccessManager.java:85) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.AccessController.login(AccessController.java:40) ~[awe-core-3.0-SNAPSHOT.jar:?]

at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[?:1.7.0_40]

at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57) ~[?:1.7.0_40]

at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[?:1.7.0_40]

at java.lang.reflect.Method.invoke(Method.java:606) ~[?:1.7.0_40]

at com.almis.awe.core.services.data.service.ServiceJava.launch(ServiceJava.java:224) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.data.service.Service.launch(Service.java:67) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.ServiceManager.callService(ServiceManager.java:181) ~[awe-core-3.0-SNAPSHOT.jar:?]

at 
com.almis.awe.core.services.controller.ServiceController.callService(ServiceController.java:44) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.manager.ActionManager.launch(ActionManager.java:70) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.services.controller.ActionController.launch(ActionController.java:39) ~[awe-core-3.0-SNAPSHOT.jar:?]

at com.almis.awe.core.threads.RequestThread.run(RequestThread.java:77) [awe-core-3.0-SNAPSHOT.jar:?]

Caused by: com.unboundid.ldap.sdk.LDAPException: 80090308: LdapErr: DSID-0C0903A9, comment: AcceptSecurityContext error, data 52e, v1db1

**AWE v3.0 - AWE Widgets (Generated on 24/03/2015  - Finished on 26/03/2015 )**

Create uploader in AWE Angular version

**AWE v3.0 - AWE Screen Engine (Generated on 26/03/2015  - Finished on 26/03/2015 )**

Allow disabling pagination element in grids

**AWE v3.0 - AWE Screen Engine (Generated on 26/03/2015  - Finished on 26/03/2015 )**

Update Highcharts js library to last version

**AWE v3.0 (Generated on 27/03/2015  - Finished on 27/03/2015 )**

En el fichero Services.xml tiene que existir el atributo "list"
El script elimina este atributo. En las queries si que hay que eliminarlo pero no en los servicios

**AWE v3.0 (Generated on 27/03/2015  - Finished on 27/03/2015 )**

Poner bien la referencia al schema

En los aplicativos es diferente porque está como "external" y no dentro del proyecto

**AWE v3.0 - AWE Widgets (Generated on 27/03/2015  - Finished on 27/03/2015 )**

Create actions for enabling and disabling dependencies

**AWE v3.0 - AWE Data Engine (Generated on 27/03/2015  - Finished on 27/03/2015 )**

Transform number with pattern is not working in fields

## **AWE v3.0.305 (Generated on 24/03/2015)**

**AWE v2.2 (Generated on 13/03/2015  - Finished on 16/03/2015 )**

Save sequence values in variable list where multiple maintain

**AWE v2.2 - AWE Data Engine (Generated on 16/03/2015  - Finished on 16/03/2015 )**

Remove unnecessary parse exceptions from methods in DateUtil  class

In java code: remove catch exception ParseException from methods that call the following methods of the class DateUtil:

-dat2SqlTime
-dat2WebTimestamp
-dat2JsDate
-dat2JsTimestamp
-web2WbsDate
-web2RdbDate
-getSystemDate

**AWE v2.2 - AWE Data Engine (Generated on 13/03/2015  - Finished on 16/03/2015 )**

Use translate in computed fields

**AWE v2.2 (Generated on 17/03/2015  - Finished on 18/03/2015 )**

Generate new bug fixing of AWE 2.2

**AWE v3.0 - AWE Data Engine (Generated on 18/03/2015  - Finished on 18/03/2015 )**

IN clause is filtering when value is empty and filter is optional

**AWE v3.0 - AWE Widgets (Generated on 10/03/2015  - Finished on 18/03/2015 )**

Create treegrid in AWE 3.0

* expandcolumn attribute is now expand-column
* tree-id and tree-parent attributes from column now belongs to grid
* See http://almglb1/awe-team/awe/wikis/grids for more information about treegrids (work in progress)

**AWE v3.0 - AWE Document Engine (Generated on 18/03/2015  - Finished on 18/03/2015 )**

Print button does not work correctly in a window with tabs.

For example in AWE in the window to text matrix when you try to print the following message is shown: "Error calling method: There has been an error calling the method".

**AWE v3.0 (Generated on 18/03/2015  - Finished on 18/03/2015 )**

Improve loading application properties

Provide ability to load the values of the properties as list, as number, ...

Clean some properties

Add these properties in config.properties file. (Section # Global variables)
># Default address parameter
>var.glb.def.adr=address
># Default view parameter
>var.glb.def.viw=view

**AWE v3.0 - AWE Data Engine (Generated on 20/11/2014  - Finished on 20/03/2015 )**

When context is reloaded database connection is lost when JDBC connection is used.

This happens during development when eclipse reloads application context. There is no error when datasources are used.

**AWE v3.0 - AWE Data Engine (Generated on 04/02/2015  - Finished on 20/03/2015 )**

Allow ServiceData to store a DataList as data containter instead of a string array

**AWE v3.0 - AWE Data Engine (Generated on 23/03/2015  - Finished on 23/03/2015 )**

Problems with webservices and varaibles
- If a list type variable doesn't have any value the service crashes
- The way in which list type variables are passed is incorrect. Pass the number of values first, and each value after
- If the type is 'DATE' and the value is '' the service crashes

**AWE v3.0 - AWE Data Engine (Generated on 24/03/2015  - Finished on 24/03/2015 )**

The dependency "set-optional" doesn't work

It changes the style of the component but not the status

**AWE v3.0 (Generated on 24/03/2015  - Finished on 24/03/2015 )
Generate a new bug fixing**

## **AWE v3.0.303 (Generated on 13/03/2015)**

**AWE v2.2 (Generated on 20/02/2015  - Finished on 20/02/2015 )**

"control-confirm-message" action is missing in schema file

**AWE v3.0 - AWE Widgets (Generated on 23/02/2015  - Finished on 23/02/2015 )**

Replace AWE layout with CSS FlexBox

Useful to improve javascript performance

**AWE v3.0 - AWE Configuration (Generated on 09/12/2013  - Finished on 05/03/2015 )**

Delete some properties files in applications unifying specific application properties in one application.properties file

**AWE v3.0 (Generated on 05/03/2015  - Finished on 05/03/2015 )**

Allow selecting the first row of a grid

**AWE v3.0 - AWE Services (Generated on 10/03/2015  - Finished on 10/03/2015 )**

Add in data controller and DataManager classes, the LaunchProtectedQuery methods must contain the alias parameter.

This parameter exists in AWE previous versions, but it has not been merged to highest versions. It is necessary for ALU treatments module.

**AWE v3.0 - AWE Document Engine (Generated on 11/03/2015  - Finished on 11/03/2015 )**

Error printing current tab in windows with Tabs

**AWE v3.0 (Generated on 13/03/2015  - Finished on 13/03/2015 )**

Upgrade to last bug fixing of ADE V1.0

**AWE v3.0 (Generated on 13/03/2015  - Finished on 13/03/2015 )**

Change ADE version to a variable ade.version.
ade.version must be defined on parent pom.xml

**AWE v3.0 (Generated on 13/03/2015  - Finished on 13/03/2015 )**

Generate a new bug fixing

