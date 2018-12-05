### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - October to November 2018**

## **AWE v3.1**

**#52951** - Bug - AWE v3.1 (David Calleja - 03/10/2018)

Corregir desactivación de tareas del scheduler

 (David Calleja - 03/10/2018)

**#52938** - Installation - AWE v3.1 - OOV (Aitziber Barrero - 03/10/2018)

Generate a new bug fixing of AWE 3.1

 (José García Jiménez - 05/10/2018)

> Se genera AWE V3.1.BF407 (V3.1.54)

**#53013** - Bug - AWE v3.1 (Edurne Gordoa - 08/10/2018)

Since the last AWE BF, the button "Login" is not visualised in the correct position in the login window (At least in FMB).

 (Isaac Serna Gómez - 10/10/2018)

**#53106** - Bug - AWE v3.1 - Scheduler (Aitor Ugarte - 17/10/2018)

Problems when registering the tasks when the scheduler launches

When the scheduler is launched it registers all the taks of the databases that exist in AweDbs table. The problem is
that it does not omit the databases that are inactive

 (Aitor Ugarte - 17/10/2018)

**#53159** - Bug - AWE v3.1 - Scheduler (Aitor Ugarte - 22/10/2018)

Mail server definition does not work correctly

In AWE it works ok but in other applications, even when the server is active, when we try to view or update the server
the screen shows that it is inactive. The problem is that when recovering the "active" value it is tranforming to
"NUMBER" without a pattern. In AWE it works because default decimal places is set to 0, but if we configure a
different number of decimals it will not work. Check if there are more cases where the same could happen.

 (Aitor Ugarte - 22/10/2018)

**#53230** - Bug - AWE v3.1 - Scheduler (Aitor Ugarte - 26/10/2018)

Verify if the scheduler works ok when the launcher is a file

Fix the following problems:

- In AweSchTskFilMod table, where the file modification date is stored the column that stores the file path (FilPth) is
VARCHAR (40). The size should be bigger.
- When the modificacion date is stored it is done in `dd/MM/yyyy` format. It should also include the time, because
nowadays it can only be executed once per day.

 (Aitor Ugarte - 26/10/2018)

**#53237** - Development - AWE v3.1 - Scheduler (Pablo Javier García Mora - 26/10/2018)

Allow scheduler to launch private maintain tasks

 (Pablo Javier García Mora - 26/10/2018)

**#53348** - Development - AWE v3.1 - OOV (Fernando Burillo - 08/11/2018)

Allow showing a text when keeping the mouse in a tree-grid cell

Nowadays, it shows the value/label but it might be interesting to show another customized text.

 (Aitor Ugarte - 08/11/2018)

 - [#53349] - Bug - AWE v3.1 - OOV (Aitor Ugarte - 08/11/2018)

Security issue in filemanager module of AWE

Path reverse security issue

 (Aitor Ugarte - 08/11/2018)

**#53374** - Development - AWE v3.1 - OOV - AWE Document Engine (Fernando Burillo - 12/11/2018)

Generate getters for columns list

Provide access over getters to the columns list in order to an specific implementation of the window printing could be
able to manage other casuistics of list definition, for example, when grid columns are not defined in the window
definition xml file, and are added dynamically in runtime window building.

 (Aitor Ugarte - 12/11/2018)

**#53373** - Development - AWE v3.1 - OOV - AWE Document Engine (Fernando Burillo - 12/11/2018)

Print selected numeric format for `object` DataList elements

When printing a list, if any value of the DataList result to export are instances of Json object and its value is numeric
the numeric type conversion is not realized. Treat this kind of data to manage the numeric printing formats.

 (Aitor Ugarte - 12/11/2018)

**#53403** - Development - AWE v3.1 (Aitor Ugarte - 13/11/2018)

Upgrade atmosphere version

Current version has a bug that is fixed in newer versions:

```
Initialize error: IllegalStateException (Cannot create a session after the response has been committed)
```

 (Aitor Ugarte - 13/11/2018)

For using this new version, if we are using Tomcat as application server it is required ugrading to 8.5
version

**#53395** - Installation - AWE v3.1 (Fernando Burillo - 13/11/2018)

Get the latest BF of ADE

 (José García Jiménez - 14/11/2018)

> Se coge ADE V1.0.BF24 en AWE.

**#53393** - Installation - AWE v3.1 (Fernando Burillo - 13/11/2018)

Generate new bug fixing of AWE 3.1

 (José García Jiménez - 14/11/2018)

> Se genera AWE V3.1.BF410 (V3.1.56)

**#53424** - Bug - AWE v3.1 - AWE Screen Engine (Pablo Javier García Mora - 14/11/2018)

Fix xss issue on error screen

 (Pablo Javier García Mora - 14/11/2018)

**#53616** - Development - AWE v3.1 (Aitor Ugarte - 29/11/2018)

User management --> Add new columns: surnames, date of birth and NIF

 (Sergio Ríos Caso - 29/11/2018)

## **AWE v3.2**

**#52878** - Installation - AWE v3.2 (Pablo Vidal - 28/09/2018)

Generate new BF AWE 3.2

 (José García Jiménez - 01/10/2018)

> Se genera AWE V3.2.BF406 (V3.2.19).

**#52992** - Bug - AWE v3.2 - AWE Data Engine (Pablo Vidal - 04/10/2018)

Error sorting grid when it has `pagination="true"`

 (Pablo Vidal - 04/10/2018)

**#53002** - Installation - AWE v3.2 (Pablo Vidal - 05/10/2018)

Nuevo BF AWE 3.2

 (José García Jiménez - 05/10/2018)

> Se genera AWE V3.2.BF408 (V3.2.20)

**#49258** - Bug - AWE v3.2 - AWE Data Engine (Pablo Vidal - 30/10/2017)

Error in `ContextHelpManager`

If you try get Navbar or LogViw screens throw an Exception.

The parameter `screenName` is empty.

```
[ERROR] [Message] Error retrieving data from the screen (Unable to read data correctly on the screen
{0})
[ERROR] [Input Parameters]:
ses_tok="633449685a713276734d6547336636794f4a49646c784f662b53337343756c6a79352b3654306b347753512f
5833493731705a7153413d3d", CometUUID=0.26251805717257626, serverAction="help",
p="{\"ses_tok\":\"633449685a713276734d6547336636794f4a49646c784f662b53337343756c6a79352b3654306b3477
53512f5833493731705a7153413d3d\",\"CometUUID\":0.26251805717257626,\"serverAction\":\"help\"}"
[ERROR] [StackTrace]
com.almis.awe.core.exception.AWException: Unable to read data correctly on the screen {0}
```

 (Pablo Vidal - 31/10/2018)

**#53345** - Bug - AWE v3.2 (Pablo Vidal - 08/11/2018)

Security issue in filemanager module of AWE

Path reverse security issue

 (Pablo Vidal - 08/11/2018)