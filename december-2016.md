### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - December 2016**

## **AWE v3.0**

**#45541** - Bug - AWE v3.0 (Fernando Burillo - 30/11/2016)

Grid line is not marked as updated when a cell is modified by a dependency in `send-operations`.

When there is a send-operation grid and there exists a dependency that modifies a cell of the grid the line is not marked as updated so the change is not done when confirming.

 (Pablo Javier García Mora - 01/12/2016)

> **Now `send-operations` grids are updated when a value is changed, NOT when a row is saved. This may cause misfunctions on selenium tests**

**#45630** - Bug - AWE v3.0 - AWE AngularJS engine (Andoni Gómez López - 14/12/2016)

AWE no funciona en versiones superiores a Tomcat 8.0.32

Se ha probado en 8.0.39 y no funciona. No se sabe donde se produce el salto exactamente.

En este link se habla del tema, la traza del error es la misma.

http://tomcat.10.x6.nabble.com/Tomcat-8-0-39-and-tomcat-8-5-8-fails-handling-requsest-td5057320.html

 (Pablo Javier García Mora - 14/12/2016)

## **AWE v3.1**

**#45558** - Development - AWE v3.1 (Pablo Vidal - 02/12/2016)

Develop a selector for change the number of rows for page.

Create a new attribute `pager-values` to manage the grid pager.

 (Pablo Vidal - 02/12/2016)

**#45581** - Development - AWE v3.1 - AWE File Engine (Pablo Vidal - 05/12/2016)

Fix `Download as zip` action in file manager

Change root path to /tmp for this action

 (Pablo Vidal - 05/12/2016)

## **AWE v3.2**

**#45649** - Installation - AWE v3.2 (Pablo Javier García Mora - 14/12/2016)

Generate a new **BF**

 (Oihane Axpe Telleriarte - 15/12/2016)

> Nuevo BF de AWE **V3.2.BF352 (3.2.1)**

**#45717** - Bug - AWE v3.2 (Isaac Serna Gómez - 22/12/2016)

El constructor de la clase SortColumn no asigna el valor de la dirección

 (Pablo Vidal - 22/12/2016)

**#45727** - Bug - AWE v3.2 - AWE Widgets (Pablo Vidal - 23/12/2016)

The `pager-values` attribute not working when  the grid has `load-all`

 (Pablo Vidal - 23/12/2016)

---