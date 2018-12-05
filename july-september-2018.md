### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - July to September 2018**

## **AWE v3.1**

**#52123** - Development - AWE v3.1 (Aitor Ugarte - 02/07/2018)

There are some e-mail elements in which `label` attribute shouldn't be required

The text that has to be added in `Subject` and `Body` elements could be recovered in a query and in these cases we
do not need to define a `label`.

 (Aitor Ugarte - 02/07/2018)

**#52136** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 03/07/2018)

Generate a new bug fixing

 (José García Jiménez - 03/07/2018)

> Se genera AWE 3.1.BF402 (v.3.1.51)

**#52183** - Development - AWE v3.1 (David Fuentes - 05/07/2018)

Modify some incorrect labels

 (David Fuentes - 05/07/2018)

**#52250** - Installation - AWE v3.1 - OOV (Joanes Inurrieta Andonegui - 12/07/2018)

Generate a new bug fixing

 (José García Jiménez - 12/07/2018)

> Se genera AWE V3.1.BF404 (V3.1.52)

**#52301** - Development - AWE v3.1 (David Fuentes - 17/07/2018)

Multiple fixes on the Scheduler classes

- Some query fixes for improving performance
- The scheduler stop method now has a parameter to define if it has to stop immediatelly, or it has to wait for currently executing jobs to finish.
- Improved the cron generation algorithm
- Added multiple variables to the execution context as helpers:
- scheduler-task = `true` :arrow\_right: Defines if the current task is being executed from the scheduler
- task-database :arrow\_right: The scheduler task defined database
- task-site :arrow\_right: The scheduler task defined site
- Added a new Scheduler Manager window to manage the executing and configured tasks inside the Quartz
Scheduler, along with some options to start, stop, restart and purge the scheduler on runtime.

 (David Fuentes - 17/07/2018)

**#52300** - Bug - AWE v3.1 (David Fuentes - 17/07/2018)

Fix the dependency Semaphore blocking thread exception

When a dependency finishes with an error, the Semaphore controlling the other of the threads gets blocked.

 (David Fuentes - 17/07/2018)

**#52323** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 19/07/2018)

Generate a new bug fixing

 (José García Jiménez - 19/07/2018)

> Se genera AWE 3.1 V3.1.BF405 (V3.1.53)

**#52793** - Bug - AWE v3.1 (Aitor Ugarte - 24/09/2018)

Checking the value of `visible` attribute of a criterion in a dependency element does not work

The following error is shown in the browser "Console":

```
TypeError: attributeMethods[attribute] is not a function
at Scope.scope.getAttribute (?serverAction=full-screen-js:183794)
at Object.scope.api.getAttribute (?serverAction=full-screen-js:127818)
at Object.getAttribute (?serverAction=full-screen-js:96026)
at checkElement (?serverAction=full-screen-js:126796)
at ?serverAction=full-screen-js:126900
at Object.forEach (?serverAction=full-screen-js:26147)
at checkDependency (?serverAction=full-screen-js:126899)
at ?serverAction=full-screen-js:127315
at Object.forEach (?serverAction=full-screen-js:26147)
at checkAndLaunch (?serverAction=full-screen-js:127310)
```

 (Aitor Ugarte - 24/09/2018)

## **AWE v3.2**

**#52167** - Installation - AWE v3.2 (Pablo Vidal - 04/07/2018)

Crear BF AWE 3.2

 (José García Jiménez - 04/07/2018)

> Se genera AWE 3.2.BF403 (V3.2.18)

**#52411** - Bug - AWE v3.2 (Pablo Javier García Mora - 30/07/2018)

Initialize AWE-REST servlet at beginning

 (Pablo Vidal - 31/07/2018)

**#52444** - Bug - AWE v3.2 (Pablo Vidal - 08/08/2018)

Fix memory issue in file-manager when do download as zip

 (Pablo Vidal - 08/08/2018)

**#52873** - Bug - AWE v3.2 - AWE AngularJS engine (Mario Bastardo Gago - 28/09/2018)

Fixing ValidationRules.js AWE 3.2

No ocurre nada al intentar validar un string con un `pattern` definido en las reglas de validación de un proyecto con
AWE 3.2, debido a que se está comparando el string contra un parámetro `parameter.value2` y no contra
`parameter.values.value2`.

Línea 108.099 - ValidationRules.js

 (Pablo Vidal - 28/09/2018)