### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - November 2017**

## **AWE v3.0**
**#49471** - Bug - AWE v3.0 - AWE Data Engine (Pablo Javier García Mora - 09/11/2017)

Fix sonar issues with connections

(Pablo Javier García Mora - 10/11/2017)

> Statement class has changed to SQLQueryBean

**#49533** - Settings - AWE v3.0 (Egoitz Garay - 15/11/2017)

Compress server responses to speedup web application loading

Test if compression can be done on Tomcat level for text responses.

(Egoitz Garay - 15/11/2017)

> When an application get's this task.
> 1.- Check and update application installation documentation to add compression and hardening
recommendations.
> 2.- Add an impact (inside the task that gets AWE into the application) so that Tomcat settings are updated when the application next delivery gets installed on production environments.
> Wiki https://git.almis.com/awe-team/awe/wikis/installation page has been updated with the settings to enable compression in Tomcat and with recommendation to enhance Tomcat's security.

**#49574** - Bug - AWE v3.0 - AWE File Engine (Pablo Javier García Mora - 17/11/2017)

AWE repeats the XML bean between libraries if not defined, instead of ignoring it

(Pablo Javier García Mora - 17/11/2017)

## **AWE v3.1**

**#49372** - Bug - AWE v3.1 (Aitor Ugarte - 03/11/2017)

`printable="excel"` attribute does not work correctly

If we define a column as printable="excel", it prints the column in excel format but the same column is printed in pdf format. This value should only be applied for excel format.

(Aitor Ugarte - 03/11/2017)

**#49562** - Development - AWE v3.1 (Jorge Bellón Climent - 16/11/2017)

Hacer mas grande la cruz de los mensajes de error

(Jorge Bellón Climent - 16/11/2017)

**#49580** - Bug - AWE v3.1 - AWE Services (Pablo Javier García Mora - 17/11/2017)

Singleton access is not valid when some threads access concurrently

(Pablo Javier García Mora - 17/11/2017)

**#49584** - Development - AWE v3.1 (Borja Unda - 17/11/2017)

New theme for altarius with corporative colours

(Borja Unda - 17/11/2017)

**#49600** - Bug - AWE v3.1 - AWE Screen Engine (Fernando Burillo - 20/11/2017)

Label in accordion item doesn't work

In accordion item translated literal is not shown, it shows the label identifier.

(Pablo Javier García Mora - 20/11/2017)

**#49601** - Installation - AWE v3.1 (Oihane Axpe Telleriarte - 20/11/2017)

Generate a new BF

(Oihane Axpe Telleriarte - 20/11/2017)

> AWE 3.1.BF374 (3.1.34)

**#49746** - Development - AWE v3.1 (Aitor Ugarte - 29/11/2017)

Allow defining a different report title for screens

There are some cases in which we might need to generate the report with a title which is different to the screen title.

Allow defining a specific title to the main report and to the elements that could be part of subreport, such as tabcontainers, windows and grids.

(Aitor Ugarte - 29/11/2017)

## **AWE v3.2**

**#49502** - Bug - AWE v3.2 (Borja Unda - 13/11/2017)

Corrections in hover and selected atributtes of grids

(Borja Unda - 13/11/2017)

**#49409** - Bug - AWE v3.2 - AWE AngularJS engine (Pablo Vidal - 06/11/2017)

Bug in update-cell action

It is necessary to check in the cell update method (component.updateCell), that the grid is not empty.

```javascript
// Update value data
component.model.values[rowIndex][columnId] = data;
```

If the grid hasn ́t rows, the js fails.

(Jorge Bellón Climent - 16/11/2017)

**#49694** - Bug - AWE v3.2 (Fernando Burillo - 27/11/2017)

Value in criteria is not loading using dependency

The value is not loading using this dependency:

```xml
<criteria style="col-xs-6 col-sm-2 col-lg-2 no-padding-left" id="CrtCmsItd" component="numeric">
  <dependency source-type="query" server-action="value" target-action="AgnCalDeaItdCms">
    <dependency-element id="tc_qnt" />
    <dependency-element id="tc_mpx" />
    <dependency-element id="tc_prx" />
    <dependency-element id="CcDev" />
    <dependency-element id="CrtAls" />
    <dependency-element id="CrtAgnCie"/>
    <dependency-element id="TrDepCL" />
    <dependency-element id="CrtCmsItdMth"/>
  </dependency>
```
(Pablo Javier García Mora - 27/11/2017)

**#49572** - Bug - AWE v3.2 - AWE Widgets (Pablo Vidal - 27/11/2017)

The parameter sort-field in grids with `load-all="true"` doesn ́t work

(Pablo Javier García Mora - 27/11/2017)
