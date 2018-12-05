### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - October 2017**

## **AWE v3.1**

**#48982** - Bug - AWE v3.1 - AWE Widgets (Nerea Ramos - 04/10/2017)

Totalizations in text-view columns do no work.

If text-view type columns are used to show a text with an icon, using compounds in queryes.xml and we need to totalize those columns, a totalization error is shown.

(Jorge Bellón Climent - 04/10/2017)

**#49025** - Bug - AWE v3.1 (Aitor Ugarte - 06/10/2017)

Query logs are not correctly generated

Each time a list type variable is replaced in the log, the next variable is replaced with NULL

(Aitor Ugarte - 06/10/2017)

**#49032** - Bug - AWE v3.1 - AWE Configuration (Pablo Javier García Mora - 06/10/2017)

The settings.json file is being shared between instances, with the token and other session information. Make it unique

(Pablo Javier García Mora - 06/10/2017)

**#49037** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 06/10/2017)

Generate a new bug fixing

(Oihane Axpe Telleriarte - 09/10/2017)

> AWE 3.1.BF368 (3.1.30)

**#49054** - Bug - AWE v3.1 - AWE Document Engine (Pablo Javier García Mora - 09/10/2017)

Grids without server-action fails to be printed with document manager

(Pablo Javier García Mora - 09/10/2017)

**#49057** - Installation - AWE v3.1 (Isaac Serna Gómez - 09/10/2017)

Generate a new bug fixing

(Oihane Axpe Telleriarte - 09/10/2017)

> AWE 3.1.BF369 (3.1.31)

**#48590** - Development - AWE v3.1 - Scheduler (Mikel Urquia - 04/09/2017)

Hacer pruebas lanzando un tratamiento con AWE Scheduler

Hacer una prueba lanzando un tratamiento con AWE Scheduler. La idea es lanzar un maintain que a su vez, vía java, llame a un tratamiento para ver si puede haber problemas con el acceso a este recurso de manera pública. Yo he hecho pruebas en local y he tenido problemas, aunque tanto el maintain como la query que ejecuta el tratamiento estén puestos como públicos.

(David Fuentes - 11/10/2017)

> El scheduler funciona bien con los tratamientos. El problema puede ser que esos tratamientos lancen maintains o queries que no sean públicos, o estén intentando acceder a una base de datos que no sea la de la first connection directamente con la variable del alias de la bbdd de la sesión.

**#49094** - Development - AWE v3.1 - Scheduler (David Fuentes - 11/10/2017)

Add a property to allow the loading of the 'quartz.properties' from an specific path instead of loading it from the classpath.

(David Fuentes - 11/10/2017)

If the scheduler needs to load the quartz.properties, define the property `scheduler.quartz.properties.file` with the path to the quartz.properties file, otherwise it will load the default properies file from Quartz jar.

**#45975** - Development - AWE v3.1 - Scheduler (Jorge Almarza - 18/01/2017)

AWE - Scheduler - Labels without text for scheduler task screen

The next labels don't have a text:

```
HELP_RUN_BUTTON, HELP_LAUNCH_STOP_BUTTON, HELP_ACTIVATE_BUTTON,
HELP_DEACTIVATE_BUTTON
```

(David Fuentes - 11/10/2017)

**#49192** - Development - AWE v3.1 (Alvaro Saavedra García del Rio - 19/10/2017)

Allow 'database' parameter in web services

(Pablo Javier García Mora - 19/10/2017)

**#49176** - Development - AWE v3.1 - AWE AngularJS engine (Mario Gisbert Marti - 19/10/2017)

PIVOT TABLE SORTERS

Allow multiple pivot sorters. Now if you create two or more pivot sorters (with client actions type set-pivot-sorter) only apply one.

(Jorge Bellón Climent - 24/10/2017)

**#49256** - Development - AWE v3.1 (Ander Idoyaga Biain - 25/10/2017)

Set help tooltip delay as property

Help tooltip delay time is set in the code directly. Change this to a property to so it can be defined by the developer.

(Pablo Javier García Mora - 25/10/2017)

## **AWE v3.2**

**#48921** - Bug - AWE v3.2 (Aitor Ugarte - 27/09/2017)

When trying to load values in a suggest-multiple using a query is not working correctly
Using the following dependency:

```xml
<criteria id="CrtAls" component="suggest-multiple" server-action="data" target-action="AgnActBokAls">
  <dependency source-type="query" target-type="input" server-action="value" target-action="AgnActBokAls" initial="true" async="true">
    <dependency-element id="CrtAgnAct"/>
  </dependency>
</criteria>
```

The query returns 5 rows but no value is loaded and the criterion remains empty.

(Jorge Bellón Climent - 03/10/2017)

**#49018** - Incidence - AWE v3.2 (Borja Unda - 05/10/2017)

There is not longer avaiable to use HTML inside a Grid component in 3.2 version.

It is needed a solution to be able using CSS styles inside a Cell in order to format diferent items statically or dinamically.

(Jorge Bellón Climent - 10/10/2017)

**#49090** - Development - AWE v3.2 (Jorge Bellón Climent - 11/10/2017)

Add tooltip to textview

(Jorge Bellón Climent - 11/10/2017)

**#49014** - Bug - AWE v3.2 (Ander Idoyaga Biain - 05/10/2017)

`select-all-rows` action not working correctly in variables of maintain

Using an action "select-all-rows" and launching a maintain with all the rows selected, the maintain is not getting the values of the columns of the selected rows in the variables `.selected`.

In case the selection is made by hand, the values of the variables are obtained correctly.

(Jorge Bellón Climent - 13/10/2017)

**#49138** - Bug - AWE v3.2 (Ander Idoyaga Biain - 16/10/2017)

Update-cell not updating style of icon

Launching an "update-cell" type client action to change the cell of a grid containing an icon, the style of the icon does not change.

(Pablo Javier García Mora - 16/10/2017)

**#49130** - Bug - AWE v3.2 (Iñigo Apraiz Romero - 16/10/2017)

Fix header behavior in AWE

In some cases the headers of a grid jump out of place when you scroll on the screen

(Jorge Bellón Climent - 16/10/2017)

**#49015** - Development - AWE v3.2 - AWE Data Engine (Pablo Vidal - 05/10/2017)

New client action update-row for refresh one row

(Jorge Bellón Climent - 19/10/2017)

**#49199** - Installation - AWE v3.2 (Pablo Vidal - 19/10/2017)

Generate new BF in AWE V3.2

(Oihane Axpe Telleriarte - 19/10/2017)

> AWE 3.2.BF370 (3.2.5)

**#49191** - Development - AWE v3.2 - AWE Maintain Engine (Pablo Vidal - 19/10/2017)

Add maintain rest service with type POST

(Pablo Javier García Mora - 20/10/2017)

**#49220** - Bug - AWE v3.2 (Iñigo Apraiz Romero - 23/10/2017)

Espacio en columna de grid no es interpretada correctamente

Se necesita meter espacios para indentar el texto. Se ha probado con espacios en blanco, &nbsp;, &#160, /t .... sin éxito.

(Jorge Bellón Climent - 23/10/2017)

**#49247** - Bug - AWE v3.2 - AWE Widgets (Pablo Vidal - 24/10/2017)

Bug: Update style for cells in UpdateRow action

(Pablo Javier García Mora - 24/10/2017)

**#49318** - Bug - AWE v3.2 - AWE Data Engine (Pablo Vidal - 30/10/2017)

Add debug trace in ServerDetectorUtil

(Pablo Vidal - 30/10/2017)

**#48735** - Bug - AWE v3.2 (Borja Unda - 31/10/2017)

Check the context manage when async dependencies are executed.

(David Fuentes - 31/10/2017)
