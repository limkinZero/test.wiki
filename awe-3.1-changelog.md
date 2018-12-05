### Almis Web Engine - **[Home](home)**
---

# **AWE 3.1 Changelog**

## **AWE v3.1.369 (Generated on 09/10/2017)**

**AWE v3.1 - AWE Document Engine (Generated on 09/10/2017 - Finished on 09/10/2017)**

Grids without server-action fails to be printed with document manager

## **AWE v3.1.368 (Generated on 09/10/2017)**

**AWE v3.1 - AWE Widgets (Generated on 04/10/2017 - Finished on 04/10/2017)**

Totalizations in text-view columns do no work.

If text-view type columns are used to show a text with an icon, using compounds in queryes.xml and we need to totalize those columns, a totalization error is shown.

**AWE v3.1 (Generated on 06/10/2017 - Finished on 06/10/2017)**

Query logs are not correctly generated

Each time a list type variable is replaced in the log, the next variable is replaced with NULL

**AWE v3.1 - AWE Configuration (Generated on 06/10/2017 - Finished on 06/10/2017)**

The settings.json file is being shared between instances, with the token and other session information. Make it unique

## **AWE v3.1.367 (Generated on 22/09/2017)**

**AWE v3.1 - AWE AngularJS engine (Generated on 31/07/2017 - Finished on 31/07/2017)**

Dependency action is not executed when has to be launched by "footerVale" attibute

When an action has to be launched using the footer value of a column it is not working.

**AWE v3.1 - AWE Screen Engine (Generated on 20/09/2017 - Finished on 20/09/2017)**

New action to set as "canceled" or "suppressed" a row in a not editable grid

It is required an action to mark as "canceled" or "suppressed" a row in a not editable grid like it is done with the "send operations" grid.

**AWE v3.1 - AWE Data Engine (Generated on 13/09/2017 - Finished on 20/09/2017)**

Add bubble charts in AWE

**AWE v3.1 - AWE Screen Engine (Generated on 20/09/2017 - Finished on 21/09/2017)**

Keep-criteria value are not loaded properly

When navigating to a "keep-criteria" window from a window that has an element with the same identificator the value for that element is not loaded properly.

**AWE v3.1 - AWE Screen Engine (Generated on 20/09/2017 - Finished on 21/09/2017)**

Suggest criteria with strict "false" is not working properly

When a suggest criteria is not strict it doesn't keep the "not suggested" value that is typed when any value is suggested.

It only works when the suggest query doesn't retrieve any value.

**AWE v3.1 - AWE Screen Engine (Generated on 21/09/2017 - Finished on 21/09/2017)**

Validation is not set by initial dependency

When a validation is set by an initial dependency in window loading, if the criteria has more validation defined and set by "initValidation" the validation defined by the dependency is already assigned and it is removed.

## **AWE v3.1.364 (Generated on 24/07/2017)**

**AWE v3.1 - AWE AngularJS engine (Generated on 03/07/2017 - Finished on 04/07/2017)**

Do not close dialog when clicking outside it

Dialogs are being closed when clicking outside them. This causes problem if it wanted to launch actions when closing dialog because this close is not taking in account.

This modification can have impact in tests if the test executes instructions to close the dialog by click outside them. Substitute this instruction by other that clicks in the closing cross:

```xml
<td>click</td>
<td>css=#[dialog-id] .modal-dialog .modal-header button.close</td>
```

Where `[dialog-id]` is the value of the `id` attribute of the dialog

**AWE v3.1 - AWE Document Engine (Generated on 04/07/2017 - Finished on 05/07/2017)**

Printing grid list loaded by data treatment is not working

When printing a window that has a grid loaded by data treatment is getting an exception because document manager is launched target as a query. Launch the server action defined in the grid so data treatment can be launched and it is also needed to return a service data in method called by "DtaGen" service to obtain the generated data to fill the list to print.

**AWE v3.1 (Generated on 06/07/2017 - Finished on 07/07/2017)**

Add modal-lg and modal-xlg to AWE

The classes modal-xl and modal-xlg are included in FMB. The have to change to a more general project.

**AWE v3.1 - AWE AngularJS engine (Generated on 07/07/2017 - Finished on 10/07/2017)**

Manage selects and inputs criteria change event

Manage the change event for selects and inputs criteria so that only when the criteria is changed by user a dependency is launched and it is not launched when criteria data is set by another dependency.

**AWE v3.1 - AWE AngularJS engine (Generated on 10/07/2017 - Finished on 11/07/2017)**

Use check initial attribute in dialogs column components to don't reset the dialog when opened

In some cases when opening a dialog associated to a grid line it has to keep some criterias with static and common for all lines values that are not loaded from the saved model. Use the check initial that now is useless for this component and don't launch the reset action when set to true.

**AWE v3.1 - AWE AngularJS engine (Generated on 10/07/2017 - Finished on 12/07/2017)**

Add update row client action to be sent from server

Add update row with row data as parameter to be sent by the server to update several fields of a row.

**AWE v3.1 (Generated on 12/07/2017 - Finished on 12/07/2017)**

Upgrade java version to 1.7

When an application gets this task it must update java version. Include the following plugin in pom.xml file, inside "build" tag. If has to be included only in the main pom.xml file. If it is already included, checks "source" and "target" versions and set them as 1.7:

```xml
<plugins>
  <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.2</version>
    <configuration>
      <source>1.7</source>
      <target>1.7</target>
    </configuration>
  </plugin>
  <plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>sonar-maven-plugin</artifactId>
    <version>2.5</version>
  </plugin>
</plugins>
```

**AWE v3.1 (Generated on 12/07/2017 - Finished on 12/07/2017)**

Fix an accesibility issue in main page (absolute positioning)

**AWE v3.1 (Generated on 13/07/2017 - Finished on 13/07/2017)**

Multiple Util classes

Add multiple util classes:

* BroadcastUtil: Utility class to broadcast actions in an easy way
* ClientActionUtil: Utility class to generate client actions easily
* ExcelUtil: Utility class to generate excel files with a fluen api design
* QueryPrintUtil: Utility class to print query results

**AWE v3.1 (Generated on 19/07/2017 - Finished on 18/07/2017)**

When filtering a grid with an SQL query it is paginated locally and the ordenation is not correct
It uses "id" column (internal column that identifies each row) to order ithe rowsbut as it is string type it orders the rows as follows: "1", "10", "11", "12"...

**AWE v3.1 (Generated on 19/07/2017 - Finished on 19/07/2017)**

When a grid is filtered from a service, it is not sending the selected row

**AWE v3.1 - AWE Data Engine (Generated on 17/07/2017 - Finished on 21/07/2017)**

DataList distinct method is not working properly

## **AWE v3.1.363 (Generated on 22/06/2017)**

**AWE v3.1 - AWE Screen Engine (Generated on 20/06/2017 - Finished on 21/06/2017)**

Don't set default value when getting criteria value from keep-criteria

When window is loaded and there are criteria that have their value set by keep-criteria, it is is being set also the default value so when doing a restore the criteria sets this value and it is not the correct behaviour.

## **AWE v3.1.361 (Generated on 16/06/2017)**

**AWE v3.1 (Generated on 18/05/2017 - Finished on 18/05/2017)**

Editar estilos de los logos para que se ajusten automáticamente al tamaño del logo.

**AWE v3.1 (Generated on 18/05/2017 - Finished on 18/05/2017)**

Editar estilos del menú para que se ajuste la altura si las opciones de menú pasan a una linea nueva

**AWE v3.1 (Generated on 30/05/2017 - Finished on 30/05/2017)**

Filter error on log tool

The log tool does not filter correctly by date. The last minute of the day is not taken in account in the filter.

**AWE v3.1 - AWE Widgets (Generated on 08/06/2017 - Finished on 09/06/2017)**

Modify file download component

Change file download component for add to the download proccess a callback response with comet/streaming message when the file is downloaded.

> Modify directive to handle the streaming response

**AWE v3.1 - AWE Screen Engine (Generated on 14/06/2017 - Finished on 15/06/2017 )**

Set default value when loading criteria value using window target

When window is loaded and there are criteria that have their value set by the window target, it is not sent also as default value so when doing a restore the criteria is reset and it is not set with the initially loaded value.

**AWE v3.1 (Generated on 01/06/2017 - Finished on 16/06/2017)**

Añadir opción de envío de mails por STARTTLS / SSL.

Añadida la opción de envío de mails con el protocolo STARTTLS y SSL, para activarlo usar la propiedad:

```
*mail.tls=true para el protocolo STARTTLS
*mail.ssl=true para el protocolo SSL/TLS
```

## **AWE v3.1.360 (Generated on 10/05/2017)**

**AWE v3.1 (Generated on 09/05/2017 - Finished on 10/05/2017)**

Add new application themes and highchart theme

**AWE v3.1 - AWE Email Engine (Generated on 08/05/2017 - Finished on 10/05/2017)**

Permitir enviar correos desde AWE con configuración mediante TLS

Se ha añadido una nueva propiedad en email.properties para poder enviar emails utilizando el protocolo TLS.

La propiedad es:

```
*mail.tls = true
```

## **AWE v3.1.359 (Generated on 21/04/2017)**

**AWE v3.0 (Generated on 16/03/2017 - Finished on 16/03/2017)**

Assign an array of String to attribute data in method setData(DataList, Integer) of class ServiceData 

When computing this array to query fields crashes when trying to cast.

**AWE v3.1 (Generated on 24/03/2017 - Finished on 24/03/2017)**

Add a copyright element for signin page

Label name must be COPYRIGHT and AWE has to define it but leave it blank

**AWE v3.1 (Generated on 03/04/2017 - Finished on 03/04/2017)**

Allow inserting any style for total/subtotal lines

There is a restriction and we only can use TOTAL or SUTBOTAL as totalisation styles. In some cases it is interesting to create aditional less" styles and use them.

**AWE v3.1 (Generated on 03/04/2017 - Finished on 03/04/2017)**

Literal manager: If translation fails, it has to create the literal anyway

Nowadays,we can't insert literals if the call to the translation API fails

**AWE v3.0 (Generated on 04/04/2017 - Finished on 05/04/2017)**

Check multiple fields validation

**AWE v3.1 (Generated on 06/04/2017 - Finished on 10/04/2017)**

Use validation "checkAtLeast" also with criteria to check if at least some elements are filled
Create a new validation requireAtLeast similar to checkAtLeast for criteria otherwise than checkboxes. Take care on 3.2, because component addresses shouldn't be affected

## **AWE v3.1.355 (Generated on 28/02/2017)**

**AWE v3.1 (Generated on 22/02/2017 - Finished on 22/02/2017)**

Context-button does not work correctly with "frozen" columns

When right-clicking in a "frozen" column, the options of the browser are shown and the context-button is shown in background (works ok in AWE 3.2 and upper versions)

## **AWE v3.1.353 (Generated on 08/02/2017)**

**AWE v3.1 (Generated on 10/01/2017 - Finished on 10/01/2017 )**

Falta traza de error al ejecutar queryes mediante el target de la ventana.

**AWE v3.1 - AWE Widgets (Generated on 13/01/2017 - Finished on 16/01/2017)**

Add a new attribute to decide the stack behaviour after closing a modal

**AWE v3.0 - AWE Widgets (Generated on 13/01/2017 - Finished on 16/01/2017)**

Issue trying to check suggest values on initial-load grid

Javascript error because selectedRowValue is not defined

**AWE v3.1 - AWE Configuration (Generated on 13/01/2017 - Finished on 16/01/2017)**

AWE does not honor disabled sites

If a site in AweSit is disabled it is taken into account when getting the list of sites (the query used is SitNamByOpeSel) returns also disable sites.
For example:

```sql
SELECT DISTINCT sit.Nam AS value, sit.Nam AS label, sit.Ord
FROM AweSit sit
JOIN AweSitModDbs sitModDbs ON (sit.IdeSit = sitModDbs.IdeSit) AND (sit.Act = 1)
JOIN AweModOpe modOpe ON (modOpe.IdeMod = sitModDbs.IdeMod)
JOIN AweMod mod ON (mod.IdeMod = modOpe.IdeMod) AND (RTRIM(mod.Nam) = RTRIM('Back Office')) AND
(mod.Act = 1)
JOIN ope ope ON (ope.IdeOpe = modOpe.IdeOpe) AND (RTRIM(ope.l1_nom) = RTRIM('mgr')) AND (ope.l1_act = 1)
UNION
SELECT DISTINCT sitPro.Nam AS value, sitPro.Nam AS label, sitPro.Ord
FROM AweSit sitPro
JOIN AweSitModDbs sitModDbs ON (sitPro.IdeSit = sitModDbs.IdeSit)
JOIN AweModPro modPro ON (modPro.IdeMod = sitModDbs.IdeMod)
JOIN AweMod mod ON (mod.IdeMod = modPro.IdeMod) AND (RTRIM(mod.Nam) = RTRIM('Back Office')) AND
(mod.Act = 1)
JOIN AwePro pro ON (pro.IdePro = modPro.IdePro) AND (RTRIM(pro.Acr) = RTRIM('MG')) AND (pro.Act = 1) ORDER BY Ord
```

First query filters active sites but second query (SitNamByOpePro) does not.

**AWE v3.1 - AWE Widgets (Generated on 24/01/2017 - Finished on 24/01/2017)**

Fix the event management in AWE

Currently the event management does last 100ms instead of being instantly. Fix this to launch event dependencies only once

**AWE v3.1 - AWE Widgets (Generated on 01/02/2017 - Finished on 03/02/2017)**

Add "number decimals" attribute in pivot table

**AWE v3.1 (Generated on 07/02/2017 - Finished on 07/02/2017)**

Send the id of the lines to the server.

**AWE v3.1 (Generated on 08/02/2017 - Finished on 08/02/2017)**

Description of "control-unique-cancel" is wrong in the wiki

It says it returns a message and cancels de queue when the query returns no data but it does the opposite (shows the message if the query returns data). Fix the description and add another action that does cancels the queue and shows the message when the query returns no data.

## **AWE v3.1.351 (Generated on 13/12/2016)**

**AWE v3.0 (Generated on 30/11/2016 - Finished on 01/12/2016)**

Grid line is not marked as updated when a cell is modified by a dependency in send-operations

When there is a send-operation grid and there exists a dependency that modifies a cell of the grid the line is not marked as updated so the change is not done when confirming.

> Now send-operations grids are updated when a value is changed, NOT when a row is saved. This may > cause misfunctions on selenium tests

**AWE v3.1 (Generated on 02/12/2016 - Finished on 02/12/2016)**

Develop a selector for change the number of rows for page

Create a new attribute 'pager-values' for manage the pager of grid

**AWE v3.1 - AWE File Engine (Generated on 05/12/2016 - Finished on 05/12/2016)**

Fix "Download as zip" action in file manager

> Change root path to /tmp for this action

## **AWE v3.1.350 (Generated on 24/11/2016)**

**AWE v3.1 - AWE Widgets (Generated on 22/11/2016 - Finished on 22/11/2016)**

Create a new button column component which launches only a server action

**AWE v3.1 (Generated on 24/11/2016 - Finished on 24/11/2016)**

When printing a report it is not stored in the right path

The DocumentManager used to divide each user reports in a folder with the user name, but nowadays this folder is not generated and stores all the reports in the path defined by "rep" property. By the way, it would be interesting to show in the log the path of the generated documents.

## **AWE v3.1.349 (Generated on 11/11/2016)**

**AWE v3.1 (Generated on 03/11/2016 - Finished on 03/11/2016)**
Suggest are not filtering values

Suggest are not filtering values, only labels, and this causes an incoherence between query output and suggest values

**AWE v3.0 - AWE Widgets (Generated on 04/11/2016 - Finished on 08/11/2016)**

When user changes fast to another screen sometimes the loading bar gets stuck

Try changing to another screen when a message is being showed

**AWE v3.1 (Generated on 08/11/2016 - Finished on 09/11/2016)**

When trying to visualize Swift messages the web browser interprets the contents as a JSON file

Make the necessary changes in order for the browser to visualize the content of the Swift file correctly.

**AWE v3.1 (Generated on 09/11/2016 - Finished on 09/11/2016)**

When a criterion is hidden and required and the validation fails it's not possible to know which criterion is

It shows a message saying "This field is required" but it would be easier for developers to find the error if the identifier of the criterion is included in the message

## **AWE v3.1.348 (Generated on 28/10/2016)**

**AWE v3.1 (Generated on 27/10/2016 - Finished on 27/10/2016)**

Select and suggest components are not filtering correctly numbers

**AWE v3.1 (Generated on 25/10/2016 - Finished on 27/10/2016)**

Allow access to one screen through an option when exists a restricted option to access the same screen

## **AWE v3.1.347 (Generated on 21/10/2016)**

**AWE v3.1 (Generated on 13/10/2016 - Finished on 13/10/2016)**

In a query field, when transforming the value to "NUMBER_PLAIN" it always takes into account the default pattern

It is interesting allowing to define a different pattern in order to transform the value with the desired number of decimals.

This is usefull when we want to print numeric components and we don't want to have duplicated columns (one for showing the data and another one which is printable).

By the way, change the wiki in order to explain how do "NUMBER" and "NUMBER_PLAIN" transformations work, and explain the kind of pattern and when to use each transformation.

**AWE v3.0 - AWE Data Engine (Generated on 13/10/2016 - Finished on 13/10/2016)**

Sql sentence syntax error when filter "IN" is not optional and list passed in variable is empty

**AWE v3.0 - AWE Widgets (Generated on 12/10/2016 - Finished on 13/10/2016)**

The filtering in the select type criterias with several options does not work well. Filtered by value instead by label.

The options in a select type criteria with several options are being filtered by value instead by label. This makes that if the options values are defined in English and you are working in Spanish, you are not gonna be able to filter them in Spanish.

## **AWE v3.1.345 (Generated on 23/09/2016)**

**AWE v3.0 (Generated on 16/06/2016 - Finished on 16/08/2016 )**

Check the behavior when working with multiple tabs with the same user session on the same filter list

**AWE v3.0 (Generated on 26/07/2016 - Finished on 17/08/2016)**

Disable navigating with tab key through invisible elements

When navigating through window element with tab key it is posible to put the focus on invisible elements. It generates problems when one of these elements are focused and then user press enter key.

**AWE v3.0 - AWE Configuration (Generated on 17/08/2016 - Finished on 17/08/2016)**

Refresh menu when updating screen restrictions

**AWE v3.1 - AWE Data Engine (Generated on 18/08/2016 - Finished on 18/08/2016)**

Sequence issue when launching a multiple insert statement

It seems that sequences are not being updated successfully

**AWE v3.1 - Generic Screens (Generated on 18/08/2016 - Finished on 18/08/2016)**

It's not possible to sort the matrix of window's restrictions by Option:

```
Tools->Configuration->Security access-> Screen access. 
```

After clicking on Search, if you click on the header of the column Option you get the error:

```
Error in query
There was a problem trying to execute an SQL query [ScrAccLst]. Please see log for more details
```

**AWE v3.1 - AWE Document Engine (Generated on 11/08/2016 - Finished on 24/08/2016)**

Fix error in DocumentController. Clean housekeeping files in export

**AWE v3.1 - AWE Maintain Engine (Generated on 24/08/2016 - Finished on 24/08/2016)**

Problems with multiple maintains and "STRINGN" type variables

When a field is "key" and the type of the variable related to it is "STRINGN", the filter created for tha maintain is always "IS NULL", even when the variable has a value.

**AWE v3.1 (Generated on 25/08/2016 - Finished on 25/08/2016)**

Load all application parameters defined on Application Parameters screen

Fix a problem while loading these parameters. We should get not only the first page of data

**AWE v3.1 (Generated on 12/09/2016 - Finished on 12/09/2016)**

TimeOut web session parameters defined in an application are not used to rewrite default values.

For example, when we set a specific value for session.timeout.idle (Time in seconds that an user session can exist without activity), the new value is not taken into account and the session without activity expires at the default value (30 minutes). Final application users want to increase this time, because it is very short for them. See and correct why the default value is not rewritten with application specific parametrisation.

**AWE v3.1 (Generated on 05/09/2016 - Finished on 12/09/2016)**

Error sorting grids with "loadall=true"

**AWE v3.1 - AWE Widgets (Generated on 13/09/2016 - Finished on 14/09/2016)**

Log viewer produces error in log sometimes

**AWE v3.1 - AWE Widgets (Generated on 14/09/2016 - Finished on 14/09/2016)**

Date validation. Check the date format pattern is right

**AWE v3.1 (Generated on 14/09/2016 - Finished on 16/09/2016)**

Add a parameter that treats swift files (.fin) as plain text files (.txt)

When using the getServerFile method from FileController in order to visualize a swift file (.fin) a parameter is necessary so that the input file can be treated as a plain text file (.txt).

**AWE v3.1 (Generated on 16/09/2016 - Finished on 16/09/2016)**

In tree-grids, take into account the value of the column "expanded".

**AWE v3.1 (Generated on 14/09/2016 - Finished on 16/09/2016)**

AWE is not taking into account the rounding mode defined in "def.num.rnd" property at the server

**AWE v3.1 - AWE Widgets (Generated on 24/08/2016 - Finished on 16/09/2016)**

Add a plugin to manage files on server with AWE

**AWE v3.1 - AWE Screen Engine (Generated on 21/09/2016 - Finished on 21/09/2016)**

Fix css styles in file manager

**AWE v3.1 - AWE Widgets (Generated on 19/09/2016 - Finished on 22/09/2016)**

Allow tab to be maximized

**AWE v3.1 (Generated on 22/09/2016 - Finished on 22/09/2016)**

Problems with TIME component validation and field transformations to "TIME"

- If one digit hour time is introduced in a "TIME" type component it shows a validation error: 

```
"Please enter a valid time between 00:00:00 and 23:59:59"
```

- When transforming a date field to "TIME" in a query, the result of the transormation is always 00:00:00

## **AWE v3.1.344 (Generated on 15/08/2016)**

**AWE v3.1 - AWE Screen Engine (Generated on 22/07/2016 - Finished on 22/07/2016)**

It is not clear when the focus is on a button If I move on in with the tab.

If Imove the cursor on a button of a screen, the button sets darker and I can see that the focus is on it.

But If I move from field to field with tab, If I set the focus on a button there is no change in the button that tells me where the focus is.

**AWE v3.1 - AWE Widgets (Generated on 21/07/2016 - Finished on 02/08/2016)**

Add a new actions in grids to allow select and unselect all rows

**AWE v3.1 - AWE Widgets (Generated on 12/08/2016 - Finished on 12/08/2016)**

Editable grid with pagination="true" and load-all="true" fails when reloading with empty data
It fills a lot of empty lines instead of retrieve an empty grid

## **AWE v3.1.343 (Generated on 18/07/2016)**

**AWE v3.1 - Scheduler (Generated on 05/04/2016 - Finished on 10/06/2016)**

Previewer window for the schedule generator. It'll show next fire times for the generated cron pattern generation window.

**AWE v3.1 - AWE Data Engine (Generated on 09/06/2016 - Finished on 15/06/2016)**

When storing a date into database with an empty variable, it tries to store a empty string instead of a null value

**AWE v3.1 - AWE Document Engine (Generated on 15/06/2016 - Finished on 15/06/2016)**

Error getting path of help document

**AWE v3.1 - AWE Widgets (Generated on 20/06/2016 - Finished on 20/06/2016)**

Suggest multiple removes some values when seeking in server by different terms

**AWE v3.1 (Generated on 21/03/2016 - Finished on 21/06/2016)**

Add a Video tag to add HTML5 videos, as well as allowing to add background videos.

**AWE v3.1 - Scheduler (Generated on 22/06/2016 - Finished on 22/06/2016)**

Add new scheduler start function to allow the RAMJobStore configured in quartz.properties

**AWE v3.1 (Generated on 30/06/2016 - Finished on 04/07/2016)**

Bug Scheduler Sql Server

Bug en Scheduler usando Sql Server al recoger el valor de la columna AvgTim

**AWE v3.0 - AWE Widgets (Generated on 13/07/2016 - Finished on 13/07/2016)**

Allow server dependencies to be launched asynchronously

**AWE v3.0 (Generated on 13/07/2016 - Finished on 13/07/2016)**

Web service requests are being attended by the same agent

When a request is done to a web-service it is sent almost always to the same agent, so they are process sequentially instead of concurrently by several agents.

**AWE v3.1 - AWE Widgets (Generated on 14/07/2016 - Finished on 15/07/2016)**

Treegrid is not being expanded if reloaded

After filter action, treegrid is not expanded as defined on initial-level attribute

**AWE v3.1 - AWE Widgets (Generated on 15/07/2016 - Finished on 15/07/2016)**

Tree grid does not accept a compound object as value

## **AWE v3.1.339 (Generated on 03/06/2016)**

**AWE v3.1 - Scheduler (Generated on 31/05/2016 - Finished on 31/05/2016)**

Fix a bug when adding objects to the task job data map.

The jobDataMap only allows Serializable objects, added the Serializable interface for the objects that are added to the jobDataMap

**AWE v3.1 - Scheduler (Generated on 31/05/2016 - Finished on 31/05/2016)**

Update the scheduler database script to the latest version, adding all the missing tables and fields.

**AWE v3.1 - Scheduler (Generated on 31/05/2016 - Finished on 31/05/2016)**

Refactorize Report class into multiple classes

Split the Report class into individual classes for each kind of report.

Add aditional information to the email report.

**AWE v3.1 - Scheduler (Generated on 31/05/2016 - Finished on 31/05/2016)**

Add the option to check a file in a local folder as file launched task.

Allow to add local folders as servers to check if a file of that folder has changed

**AWE v3.1 - Scheduler (Generated on 31/05/2016 - Finished on 31/05/2016)**

Add a property file for the scheduler basic parameter definition

**AWE v3.1 - AWE Widgets (Generated on 02/06/2016 - Finished on 02/06/2016)**

Fix restore issue on hidden criteria

**AWE v3.1 - AWE Data Engine (Generated on 01/06/2016 - Finished on 02/06/2016)**

SQL extractor engine fails on insert, update or delete, but launchs them

**AWE v3.1 - Scheduler (Generated on 02/06/2016 - Finished on 03/06/2016)**

Scheduler - Ignore case when select maintain

## **AWE v3.1.336 (Generated on 27/05/2016)**

**AWE v3.1 (Generated on 11/04/2016 - Finished on 12/04/2016)**

Login error with HSQL module

Message: " usuario no tiene privilegios suficientes o objeto no encontrado: OPEPAS "

May be the script structure is outdated.

**AWE v3.0 - AWE Data Engine (Generated on 13/04/2016 - Finished on 14/04/2016)**

Use the formatted string value in numeric fields with a transform

When having a numeric field in a query with a transform the CellData that represents this field is transformed to a String type CellData. Instead of that use the "string value" field of the CellData to keep the formatted numeric and also keep the numeric type (Double, Long, Integer, etc) of the CellData.

**AWE v3.0 - AWE Document Engine (Generated on 13/04/2016 - Finished on 14/04/2016)**

Format numeric types when printing from window

When executing the generic print the numeric types are not formatted in the selected types that are available in the printing dialog.

**AWE v3.1 (Generated on 28/04/2016 - Finished on 29/04/2016)**

Fix javascript problem while loading null values on different components

**AWE v3.0 - AWE Widgets (Generated on 12/05/2016 - Finished on 12/05/2016)**

The columns in the TreeGrid are incorrectly aligned in Firefox

**AWE v3.0 (Generated on 13/05/2016 - Finished on 13/05/2016)**

The name of the pdf is in upper case when printing specific reports. It should be in lower case

> The task was initially introduced in FMB, so when FMB 18.3 gets this task ask Aitor Ugarte to  close task #42395

**AWE v3.0 (Generated on 12/05/2016 - Finished on 16/05/2016)**

Add pdf tests for different screens

Check the tests where the print is done and compare these files. Check also other steps where the print step and pdf comparison could be added.

**AWE v3.0 (Generated on 18/05/2016 - Finished on 18/05/2016)**

Some dependencies in suggest component do not work

For example, if we try to set the value that is taken from another criterion, the dependency is launched but the value of the component is not updated.

**AWE v3.0 (Generated on 18/05/2016 - Finished on 18/05/2016)**

If we write any value (not date) in a date type criterion and move the focus, the shown value and the selected are different

The steps are as follows (this is an example):

- Write "4" value in a date type criterion
- Move the focus outside the criterion
- The value that is shown in the criterion is the current date but the internal value ('selected' attribute of the scope) is "4".

So we expect to send current date to the server but it is sending the value that we have previously written.

> * Is the same task as 40838 not solved

**AWE v3.1 - AWE Widgets (Generated on 19/05/2016 - Finished on 19/05/2016)**

Loading bar keeps visible even if timeout has finished

**AWE v3.0 (Generated on 19/05/2016 - Finished on 19/05/2016)**

Bug in the grid footer when visualized lines are displayed

When the attribute of the grid max=0, the number of lines shown is wrong.

**AWE v3.1 (Generated on 19/05/2016 - Finished on 19/05/2016)**

On the grid with small format the pagination control cannot be used

**AWE v3.0 (Generated on 18/04/2016 - Finished on 23/05/2016)**

Maintain functionality of AWE 2.2 that allows to maintain selected order in a grid component.

**AWE v3.0 (Generated on 19/05/2016 - Finished on 24/05/2016)**

New targeted message action

Generate new targeted message action for messages next to fields

**AWE v3.0 (Generated on 27/05/2016 - Finished on 27/05/2016)**

The filtered-calendar is not working properly when the valid dates are loaded with a dependency

## **AWE v3.1.330 (Generated on 08/04/2016)**

**AWE v3.1 - AWE Data Engine (Generated on 05/04/2016  - Finished on 05/04/2016 )**

Add a new attribute and property to set the database owner

Update sch files in your project

> Add new property to database.properties:
>
> ```
> ################################################
> # Default schema of tables
> ################################################
>
> var.dbs.sch=
> ```

**AWE v3.1 - Generic Screens (Generated on 05/04/2016  - Finished on 05/04/2016 )**

Change the criteria names on Profile screen to CrtXXX
Because when you go from User screen to Profile screen with more than one row selected, the application shows an error

**AWE v3.1 - AWE Widgets (Generated on 05/04/2016  - Finished on 07/04/2016 )**

Reset and restore functionalities are not working on treegrid

**AWE v3.1 - AWE Widgets (Generated on 05/04/2016  - Finished on 07/04/2016 )**

Initial dependencies on treegrid are not working

**AWE v3.1 - AWE Widgets (Generated on 07/04/2016  - Finished on 07/04/2016 )**

Add a new action to allow updating a line in a grid

**AWE v3.1 - AWE Widgets (Generated on 07/04/2016  - Finished on 07/04/2016 )**

Add a new action to allow copying a line in a grid instead of adding an empty one

**AWE v3.1 (Generated on 08/04/2016  - Finished on 08/04/2016 )**

Generate a new BF of AWE 3.1

## **AWE v3.1.328 (Generated on 04/04/2016)**

**AWE v3.1 (Generated on 21/03/2016  - Finished on 21/03/2016 )**

Set default value of strict attribute to true and add this attribute to column components

**AWE v3.0 (Generated on 23/03/2016  - Finished on 23/03/2016 )**

Leading zeros 'lZero' behaviour in autonumeric doesn't work

When setting the number format "lZero='Keep'" to the input "numeric" it doesn't keep the leading zeroes.

**AWE v3.1 - AWE Widgets (Generated on 29/03/2016  - Finished on 29/03/2016 )**

In a suggest component if you search with spacebar all values should be retrieved

**AWE v3.1 - AWE Widgets (Generated on 29/03/2016  - Finished on 29/03/2016 )**

The save and cancel button are not shown in an editable treegrid

**AWE v3.1 (Generated on 01/04/2016  - Finished on 04/04/2016 )**

Generate new bug fixing of AWE 3.1

## **AWE v3.1.326 (Generated on 03/03/2016)**

**AWE v3.1 - Scheduler (Generated on 11/02/2016  - Finished on 11/02/2016 )**

Add properties file for the scheduler to allow clustering.

**AWE v3.1 (Generated on 16/02/2016  - Finished on 16/02/2016 )**

Problem with watchers while initializing checkbox with initial dependencies

**AWE v3.1 - AWE AngularJS engine (Generated on 16/02/2016  - Finished on 16/02/2016 )**

Actions don't update component radio values

When a dependency is triggered to launch an action which updates a component radio value, it doesn't update it's value in spite of the callback gets the correct format and value.

**AWE v3.1 - AWE Screen Engine (Generated on 17/02/2016  - Finished on 17/02/2016 )**

Target actions with initial-load="value" are launched twice

**AWE v2.2 (Generated on 15/02/2016  - Finished on 22/02/2016 )**

Generate new bug fixing

**AWE v3.1 - AWE Data Engine (Generated on 24/02/2016  - Finished on 24/02/2016 )**

Add the 'INSERT INTO SELECT' statement

**AWE v3.1 - AWE Data Engine (Generated on 25/02/2016  - Finished on 25/02/2016 )**

Allow the definiton of fields as variables or values in queries

**AWE v3.1 (Generated on 26/02/2016  - Finished on 03/03/2016 )**

Generate new bugfixing of AWE

It has database scripts to be executed

## **AWE v3.1.324 (Generated on 11/02/2016)**

**AWE v3.1 (Generated on 04/02/2016  - Finished on 04/02/2016 )**

Type "STRINGN" is not recovering well the list values. See the treatment for the "STRING" type

**AWE v3.1 - AWE Widgets (Generated on 04/02/2016  - Finished on 04/02/2016 )**

An error is shown when trying to set a value returned by a query to a suggest type criterion

The dependency that tries to update the suggest value is defined as follows:

```xml
<dependency source-type="action" initial="true">
  <dependency-element id="Txt" condition="eq" value="rellenaSuggest"/>
  <dependency-action type="server" server-action="value" target-action="PrnAct" target="Sug"/>
</dependency>
```

The javascript error is the following one:

```
TypeError: Cannot read property 'length' of undefined
at Object.Control.formatDataList (?serverAction=full-screen-js:104366)
at Scope.scope.getSpecificFields (?serverAction=full-screen-js:172986)
at Object.scope.api.getSpecificFields (?serverAction=full-screen-js:109779)
at Object.ServerData.launchServerAction (?serverAction=full-screen-js:86051)
at Object.FormActions.server (?serverAction=full-screen-js:104655)
at ?serverAction=full-screen-js:105020
at Scope.$broadcast (?serverAction=full-screen-js:40697)
at Object.Utilities.publish (?serverAction=full-screen-js:80622)
at Object.Action.launchAction (?serverAction=full-screen-js:84734)
at ?serverAction=full-screen-js:84747
```

**AWE v3.1 (Generated on 04/02/2016  - Finished on 05/02/2016 )**

Use variable sessions with dates with suitable type

Session variable are kept as String type and when a variable with a date is used as parameter of a query or maintain there are problems with the format. The variable should be stored with the right type and use such at the parameter.

**AWE v3.1 - AWE Screen Engine (Generated on 05/02/2016  - Finished on 05/02/2016 )**

Add a new attribute in dependencies to know the number of selected elements in a multiselection criterion like select multiple

Or suggest multiple

**AWE v3.1 - AWE Configuration (Generated on 05/02/2016  - Finished on 05/02/2016 )**

Make the loading timeout of screen phases to be defined in settings

**AWE v3.1 (Generated on 09/02/2016  - Finished on 09/02/2016 )**

Radio buttons are not working ok

It seems the last radio button is selected always. Although we retrieve a value for one of the radio buttons it doesn't select the one it should select.

**AWE v3.1 - AWE AngularJS engine (Generated on 09/02/2016  - Finished on 09/02/2016 )**

Radio button components are not sent as parameters on server-print actions

**AWE v3.1 (Generated on 10/02/2016  - Finished on 10/02/2016 )**

Review the "Reload" action because is not working as expected.

**AWE v3.1 (Generated on 08/02/2016  - Finished on 11/02/2016 )**

Get last bug fixing of ADE 1.0

**AWE v3.1 - AWE Widgets (Generated on 11/02/2016  - Finished on 11/02/2016 )**

Radio button dependencies block screen load

**AWE v3.1 (Generated on 04/02/2016  - Finished on 11/02/2016 )**

Generate a new AWE BF

There is a database script that must be applied on final applications

## **AWE v3.1.323 (Generated on 27/01/2016)**

**AWE v3.0 (Generated on 11/12/2015  - Finished on 15/12/2015 )**

Get the last bug fixing of ADE 1.0

**AWE v3.1 - Scheduler (Generated on 11/12/2015  - Finished on 16/12/2015 )**

Manage calendars from the database and add them to a task to ignore those days in it's schedule.

Load/Insert/Update/Delete calendars from the database to the scheduler.

Assign one calendar from the scheduler to a Job.

Remove calendars from Jobs and database before deleting them from the scheduler.

**AWE v3.1 - Scheduler (Generated on 17/12/2015  - Finished on 17/12/2015 )**

Load maintain variables to the variable list when creating a new maintain task for usability purposes

**AWE v3.1 - AWE Email Engine (Generated on 21/12/2015  - Finished on 21/12/2015 )**

Add attribute value in email message

**AWE v3.1 - Scheduler (Generated on 21/12/2015  - Finished on 22/12/2015 )**

Send different types of reports when the task finishes.

**AWE v3.1 - Scheduler (Generated on 23/12/2015  - Finished on 23/12/2015 )**

Create a service for manual execution of a task

**AWE v3.0 (Generated on 30/12/2015  - Finished on 30/12/2015 )**

Add a new action to serverActionEnum in the screen.xsd

Add a new action to serverActionEnum in the screen.xsd in order to be possible to use ALU Treatments

**AWE v3.1 - Scheduler (Generated on 23/12/2015  - Finished on 07/01/2016 )**

Execute task dependencies when the task finishes

**AWE v3.1 (Generated on 07/01/2016  - Finished on 07/01/2016 )**

Bad performance initializing select multiple

**AWE v3.1 - Scheduler (Generated on 08/01/2016  - Finished on 11/01/2016 )**

Execute dependencies as synchronous or asynchronous depending on their configuration.

**AWE v3.1 - Scheduler (Generated on 11/01/2016  - Finished on 11/01/2016 )**

Add seconds to the scheduler configuration options

**AWE v3.1 - Scheduler (Generated on 11/01/2016  - Finished on 11/01/2016 )**

Modify the broadcast reports to notify only selected users

**AWE v3.1 - Scheduler (Generated on 11/01/2016  - Finished on 13/01/2016 )**

Add contextual menu to the dependencies grid to allow the addition of new files on the top and bottom of the grid

**AWE v3.1 - Scheduler (Generated on 15/01/2016  - Finished on 18/01/2016 )**

Allow FTP connections for the scheduler to check for file modifications

**AWE v3.1 - AWE Data Engine (Generated on 18/01/2016  - Finished on 19/01/2016 )**

Allow just one value of a variable on a multiple maintain

Fix a problem with variables having one single value in multiple maintains

**AWE v3.1 - AWE Data Engine (Generated on 19/01/2016  - Finished on 20/01/2016 )**

Problems with maintains using batch driver functionality

Close prepared statement only at the end of the execution of multiple maintain

**AWE v3.1 - AWE Security (Generated on 25/01/2016  - Finished on 26/01/2016 )**

Add a new OpePas field to the user table to save the new SHA-256 hashed passwords.

- Add a new field (OpePas) in the Ope table to store the new SHA-256 passwords.
- Modify the user login and update maintains and functions in order to manage them with the new password or create it if it doesn't exists yet.
- Replace STRING_HASH variable type for STRING_HASH_RIPEMD160 and add a new variable type STRING_HASH_SHA for encoding the new passwords.
- Replaced STRING_HASH variable type for STRING_HASH_RIPEMD160 and added a new variable type STRING_HASH_SHA for hashing with SHA-256.

## **AWE v3.1.319 (Generated on 14/10/2015)**

**AWE v3.0 - AWE Widgets (Generated on 08/10/2015  - Finished on 08/10/2015 )**

Fix window issue with IE (it shows with zero height)

**AWE v3.0 - AWE Document Engine (Generated on 09/10/2015  - Finished on 09/10/2015 )**

When printing a document, the name of the generated PDF files are in uppercase.

They should be as in AWE 2.0, in lowercase.

**AWE v3.0 - AWE Widgets (Generated on 12/10/2015  - Finished on 12/10/2015 )**

Allow the window maximize and resizable components to work together

Also, create new compile, test, and sonar task for jenkins (Copy from awe 0.0)

