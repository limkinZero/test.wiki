### Almis Web Engine - **[Home](home)**
---

# **AWE 3.2 Changelog**

## **AWE v3.2.366 (Generated on 01/09/2017)**

**AWE v3.1 - AWE Data Engine (Generated on 03/07/2017 - Finished on 04/07/2017)**

Add client actions when loading window data using target

When window is being loaded and it data is requested to the window target be able also to add client actions to be launched when window has loaded in browser

**AWE v3.1 - AWE AngularJS engine (Generated on 03/07/2017 - Finished on 04/07/2017 )**

Do not close dialog when clicking outside it

Dialogs are being closed when clicking outside them. This causes problem if it wanted to launch actions when closing dialog because this close is not taking in account.

This modification can have impact in tests if the test executes instructions to close the dialog by click outside them. Substitute this instruction by other that clicks in the closing cross:

```xml
<td>click</td>
<td>css=#[dialog-id] .modal-dialog .modal-header button.close</td>
```
Where `[dialog-id]` is the value of the `id` attribute of the dialog

**AWE v3.2 (Generated on 06/07/2017 - Finished on 06/07/2017 )**

When printing numeric columns, it prints the internal values instead of printing the value the user is viewing

For example, it could happen that the user is viewing 414 value because the number is formatted to zero decimals but the data that comes from the server and the one that is printed 414.123. That is wrong because it has to print the data the user is viewing.

**AWE v3.1 (Generated on 06/07/2017 - Finished on 07/07/2017)**

Add modal-lg and modal-xlg to AWE

The classes modal-xl and modal-xlg are included in FMB. The have to change to a more general project.

**AWE v3.2 (Generated on 06/07/2017 - Finished on 10/07/2017)**

Group-header component mismatches the grid header

If the label value of the group-header element is longer than the sum of the charlengths of the columns below, the header of the grid gets mismatched.

In AWE 3.1 in this case maintains the width of the sum of the columns below and shows the group-header label with a dotted line (...)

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

**AWE v3.2 - AWE AngularJS engine (Generated on 21/07/2017 - Finished on 21/07/2017)**

Module validation is not working properly

The module validation used in window to check if an input numeric is multiple of another value is not working well.

**AWE v3.1 (Generated on 27/07/2017 - Finished on 27/07/2017)**

Correct french literals

There are some literals which are not translated (its label is shown in english) and others that are not correct. Fix them.

**AWE v3.2 (Generated on 27/07/2017 - Finished on 28/07/2017)**

Allow printing the data recovered from the query

Printing engine was modified in order to the data the user is viewing in the screen. Anyway, there are some cases in which the grids are paginated in the server, so we only have the data of the current page and if the user chooses to print the screen it will only print the lines of the current page. Add an option to print the data returned by the query for those
special cases.

**AWE v3.1 - AWE AngularJS engine (Generated on 31/07/2017 - Finished on 31/07/2017)**

Dependency action is not executed when has to be launched by "footerVale" attibute

When an action has to be launched using the footer value of a column it is not working.

**AWE v3.2 (Generated on 28/08/2017 - Finished on 01/09/2017)**

Update-model is not working with numeric criteria

It seems it is trying to update the "selected" with an array an the criterion is not correctly updated

## **AWE v3.2.362 (Generated on 21/06/2017)**

**AWE v3.2 (Generated on 02/03/2017 - Finished on 02/03/2017)**

Tabs label can't be updated with a service fill action

**AWE v3.1 (Generated on 07/03/2017 - Finished on 07/03/2017)**

Fix error on dialogs context menu

**AWE v3.2 - AWE Widgets (Generated on 08/03/2017 - Finished on 08/03/2017)**

Text on grid rows is not selectable

**AWE v3.2 - AWE Widgets (Generated on 08/03/2017 - Finished on 08/03/2017)**

Some labels are not being translated when changing languages

**AWE v3.1 - Scheduler (Generated on 09/03/2017 - Finished on 09/03/2017)**

Impacto en el las tablas del planificador de tareas

> Aplicar el script de la carpeta de sql/awe_scheduler_tables_script.sql

**AWE v3.2 (Generated on 13/03/2017 - Finished on 13/03/2017)**

Is needed a validation for components to check if there are no numbers in a string value

**AWE v3.0 (Generated on 16/03/2017 - Finished on 16/03/2017)**

Assign an array of String to attribute data in method setData(DataList, Integer) of class ServiceData

When computing this array to query fields crashes when trying to cast.

**AWE v3.2 - AWE Data Engine (Generated on 23/03/2017 - Finished on 23/03/2017)**

Error validating a column with empty value

Check if selected is empty before validate

**AWE v3.1 (Generated on 24/03/2017 - Finished on 24/03/2017)**

Add a copyright element for signin page

Label name must be COPYRIGHT and AWE has to define it but leave it blank

**AWE v3.2 (Generated on 27/03/2017 - Finished on 27/03/2017)**

Download buttons doesn't work in grid

**AWE v3.1 (Generated on 03/04/2017 - Finished on 03/04/2017)**

Allow inserting any style for total/subtotal lines

There is a restriction and we only can use TOTAL or SUTBOTAL as totalisation styles. In some cases it is interesting to create aditional **less** styles and use them.

**AWE v3.1 (Generated on 03/04/2017 - Finished on 03/04/2017)**

Literal manager: If translation fails, it has to create the literal anyway

Nowadays,we can't insert literals if the call to the translation API fails

**AWE v3.2 - AWE Widgets (Generated on 04/04/2017 - Finished on 04/04/2017)**

Non optional select criteria should select first element on list when reloaded

**AWE v3.0 (Generated on 04/04/2017 - Finished on 05/04/2017)**

Check multiple fields validation

**AWE v3.1 (Generated on 06/04/2017 - Finished on 10/04/2017)**

Use validation "checkAtLeast" also with criteria to check if at least some elements are filled

Create a new validation `requireAtLeast` similar to `checkAtLeast` for criteria otherwise than checkboxes. Take care on 3.2, because component addresses shouldn't be affected

**AWE v3.2 (Generated on 11/04/2017 - Finished on 11/04/2017 )

Dynamic grid columns doesn't work in editable mode

When a grid loads the columns dynamically doesn't show the values and the cells cannot be edited

**AWE v3.2 (Generated on 28/04/2017 - Finished on 28/04/2017)**

Filemanager doesn't show the correctly files date

**AWE v3.2 (Generated on 09/05/2017 - Finished on 09/05/2017)**

The reset/restore actions do not work well

If we reset/restore a screen, the "previous" attribute of criteria is not restored and if we select again the same value that was selected before the "reset" the dependencies associated to this criterion are not launched

**AWE v3.1 (Generated on 08/05/2017 - Finished on 09/05/2017)**

Validación para que no haya elementos repetidos en alguna columna de un grid

Realizar una validación para que no se introduzcan elementos repetidos en alguna columna editable de un grid.

**AWE v3.1 (Generated on 09/05/2017 - Finished on 10/05/2017)**

Add new application themes and highchart theme

**AWE v3.1 - AWE Email Engine (Generated on 08/05/2017 - Finished on 10/05/2017)**

Permitir enviar correos desde AWE con configuración mediante TLS

Se ha añadido una nueva propiedad en email.properties para poder enviar emails utilizando el protocolo
TLS.

La propiedad es:

```
*mail.tls = true
```

**AWE v3.2 (Generated on 08/05/2017 - Finished on 11/05/2017)**

Insert column-id for the columns that have no component

Selenium tests fail if we try to check the value of a celll with the following address:

```
css=[grid-id='GrdBkgCanLst'] [row-id='1'] [column-id='tc_spt']:contains('InverAlter')
```

If the column has a component it works ok but we get a timeout when the column has no component.

**AWE v3.1 (Generated on 12/05/2017 - Finished on 12/05/2017)**

When printing to excel, allow printing numeric columns as numeric excel fields

Nowadays, if we print a screen in excel format, the numbers are stored as text and it is not possible to make operations with these cells

**AWE v3.1 (Generated on 18/05/2017 - Finished on 18/05/2017)**

Editar estilos de los logos para que se ajusten automáticamente al tamaño del logo.

**AWE v3.1 (Generated on 18/05/2017 - Finished on 18/05/2017)**

Editar estilos del menú para que se ajuste la altura si las opciones de menú pasan a una linea nueva

**AWE v3.2 (Generated on 18/05/2017 - Finished on 19/05/2017)**

If we don't set a charlength for a column, it is setting 0 pixels for the column and it is not shown correctly

**AWE v3.2 (Generated on 18/05/2017 - Finished on 19/05/2017)**

Dependencies that have currentRowValue as dependency-element do not work well always

If we change the cell directly, the dependencies are launched but if the change is given externally (for instance, clicking in a button), the dependencies are not launched

**AWE v3.2 (Generated on 22/05/2017 - Finished on 22/05/2017)**

Dependencies associated to hidden columns are not launched

**AWE v3.2 (Generated on 24/05/2017 - Finished on 25/05/2017)**

Superheaders don't align well.

It seems that row number column hasn't been taken into account to calculate superheaders size

**AWE v3.2 - AWE Widgets (Generated on 29/05/2017 - Finished on 29/05/2017)**

Unit label doesn't work on text-view component inside columns

**AWE v3.1 (Generated on 30/05/2017 - Finished on 30/05/2017)**

Filter error on log tool

The log tool does not filter correctly by date. The last minute of the day is not taken in account in the filter.

**AWE v3.2 (Generated on 31/05/2017 - Finished on 31/05/2017)**

If a column does not have "charlenght" attribute its width is not correct

It sets a width of 30 pixels but it is too small

**AWE v3.2 - AWE Services (Generated on 01/06/2017 - Finished on 01/06/2017)**

Error with service change-log-level

The request parameter logLevel and logName are not take account

**AWE v3.2 (Generated on 08/06/2017 - Finished on 08/06/2017)**

Literal Manager: After modifying a literal, the grid in the right side is not reloaded

**AWE v3.1 - AWE Widgets (Generated on 08/06/2017 - Finished on 09/06/2017)**

Modify file download component

Change file download component for add to the download proccess a callback response with comet/streaming message when the file is downloaded.

> Modify directive to handle the streaming response

**AWE v3.1 - AWE Screen Engine (Generated on 14/06/2017 - Finished on 15/06/2017)**

Set default value when loading criteria value using window target

When window is loaded and there are criteria that have their value set by the window target, it is not sent also as default value so when doing a restore the criteria is reset and it is not set with the initially loaded value.

**AWE v3.2 (Generated on 16/06/2017 - Finished on 16/06/2017)**

Change printing engine in order to print the data the user is viewing in the screen

Nowadays it runs the query related to the grid and prints the data returned by the query. In some cases, the data of the screen and the data returned by the query could be different.

If any application has its own printing dialog (PrnOpt.xml), it has to be modified in order to include all the criteria of "ADVANCE" tab (this tab can be found in AWE PrnOpt.xml screen). If there is any doubt with this impact ask Aitor Ugarte.

**AWE v3.1 (Generated on 01/06/2017 - Finished on 16/06/2017)**

Añadir opción de envío de mails por STARTTLS / SSL.

Añadida la opción de envío de mails con el protocolo STARTTLS y SSL, para activarlo usar la propiedad:

```
*mail.tls=true para el protocolo STARTTLS
*mail.ssl=true para el protocolo SSL/TLS
```

## **AWE v3.2.354 (Generated on 17/02/2017)**

**AWE v3.2 (Generated on 22/12/2016 - Finished on 22/12/2016)**

El constructor de la clase SortColumn no asigna el valor de la dirección

**AWE v3.2 - AWE Widgets (Generated on 23/12/2016 - Finished on 23/12/2016)**

The "pager-values" attribute not working when the grid has "load-all"

**AWE v3.2 - AWE Widgets (Generated on 10/01/2017 - Finished on 10/01/2017)**

Update fontawesome to version 4.7.0

**AWE v3.1 (Generated on 10/01/2017 - Finished on 10/01/2017)**

Falta traza de error al ejecutar queryes mediante el target de la ventana.

**AWE v3.1 - AWE Widgets (Generated on 13/01/2017 - Finished on 16/01/2017)**

Add a new attribute to decide the stack behaviour after closing a modal

**AWE v3.0 - AWE Widgets (Generated on 13/01/2017 - Finished on 16/01/2017)**

Issue trying to check suggest values on initial-load grid

Javascript error because selectedRowValue is not defined

**AWE v3.2 - AWE Widgets (Generated on 13/01/2017 - Finished on 16/01/2017)**

Allow multiple icons in one column to generate animations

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

**AWE v3.2 (Generated on 30/01/2017 - Finished on 30/01/2017)**

Solo se visualiza una linea del grid en IE 11.

**AWE v3.2 (Generated on 30/01/2017 - Finished on 31/01/2017)**

Los componentes checkbox no funcionan en los grid

- Cuando se pincha sobre un checkbox en un grid editable no pone la fila en modo edición.
- No actualiza el checkbox cuando se establecen sus valores mediante una query, siempre aparecen marcados aunque se envíe el valor 0 desde la query.

**AWE v3.2 (Generated on 01/02/2017 - Finished on 01/02/2017)**

El grid no recupera los valores seleccionados al volver de otra pantalla en AWE 3.2

**AWE v3.2 (Generated on 01/02/2017 - Finished on 01/02/2017)**

Error resize uigrid component in IE

**AWE v3.2 - AWE Screen Engine (Generated on 01/02/2017 - Finished on 01/02/2017)**

Error change view in IE

When you change one screen, it show the old view after load the new one.

**AWE v3.1 - AWE Widgets (Generated on 01/02/2017 - Finished on 03/02/2017)**

Add "number decimals" attribute in pivot table

**AWE v3.2 - AWE Data Engine (Generated on 07/02/2017 - Finished on 07/02/2017)**

Add validation rule for check the lenght of criteria is equal to one value

**AWE v3.1 (Generated on 07/02/2017 - Finished on 07/02/2017)**

Send the id of the lines to the server.

**AWE v3.1 (Generated on 08/02/2017 - Finished on 08/02/2017)**

Description of "control-unique-cancel" is wrong in the wiki

It says it returns a message and cancels de queue when the query returns no data but it does the opposite (shows the message if the query returns data). Fix the description and add another action that does cancels the queue and shows the message when the query returns no data.

**AWE v3.2 - HSQL (Generated on 08/02/2017 - Finished on 09/02/2017)**

HSQL Database does not admit two applications in the same application server

**AWE v3.2 - AWE Widgets (Generated on 16/02/2017 - Finished on 16/02/2017)**

Fix error with sortable atttribute in component grid

**AWE v3.2 - AWE Widgets (Generated on 16/02/2017 - Finished on 16/02/2017)**

Can't set grid columns as non-movable

There is no attribute to set a column as non-movable in the grid component.