### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - August 2016**

## **AWE v3.0**

**#43631** - Bug - AWE v3.0 (Borja Unda - 16/06/2016)

Check the behavior when working with multiple tabs with the same user session on the same filter list

 (Pablo Javier García Mora - 16/08/2016)

**#44070** - Development - AWE v3.0 (Fernando Burillo - 26/07/2016)

Disable navigating with tab key through invisible elements
When navigating through window element with tab key it is possible to put the focus on invisible elements. It generates problems when one of these elements are focused and then user press enter key.

 (Pablo Javier García Mora - 17/08/2016)

**#44219** - Development - AWE v3.0 - AWE Configuration (Pablo Javier García Mora - 17/08/2016)

Refresh menu when updating screen restrictions

 (Pablo Javier García Mora - 17/08/2016)

---

## **AWE v3.1**

**#44034** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 21/07/2016)

Add a new actions in grids to allow select and unselect all rows

 (Pablo Javier García Mora - 02/08/2016)

> Added two new actions:
> - `select-all-rows`
> - `unselect-all-rows`
>
> See more at:
> [https://wiki.almis.com/awe-team/awe/wikis/actions#component-actions](https://wiki.almis.com/awe-team/awe/wikis/actions#component-actions)


**#44197** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 12/08/2016)

Editable grid with pagination="true" and load-all="true" fails when reloading with empty data
It fills a lot of empty lines instead of retrieve an empty grid

 (Pablo Javier García Mora - 12/08/2016)

**#44203** - Settings - AWE v3.1 - AWE Configuration (Pablo Javier García Mora - 16/08/2016)

Update the log4j2 version

 (Pablo Vidal - 16/08/2016)


> - Rename your file log4j2.properties to log4j2-app.properties
> - Add these new properties:
```
> # Delete files if size exceeds more than this number
> log.del.if.size.exceeds=500 MB
> # Delete files if days exceeds more than this number
> log.del.if.days.exceeds=15d
```
> 
> - In the same file, modify the property "log.pattern.file" to
```
> # File pattern for rolling
> log.pattern.file=_%d{yyyy-MM-dd}-%i
```
> - In the file log4j2.xml, replace the text "bundle:log4j2" to "bundle:log4j2-app". As an example, > you can use the log4j2.xml of AWE


**#44236** - Bug - AWE v3.1 - AWE Data Engine (Pablo Javier García Mora - 18/08/2016)

Sequence issue when launching a multiple insert statement
It seems that sequences are not being updated successfully

 (Pablo Javier García Mora - 18/08/2016)

**#44227** - Bug - AWE v3.1 - ALM - Generic Screens (Ramon Martinez Gil - 18/08/2016)

It's not possible to sort the matrix of window's restrictions by Option

Tools->Configuration->Security access-> Screen access. After clicking on Search, if you click on the header of the column Option you get the error:


Error in query


There was a problem trying to execute an SQL query [ScrAccLst]. Please see log for more details

 (Aitor Ugarte - 18/08/2016)

**#44173** - Bug - AWE v3.1 - AWE Document Engine (Pablo Vidal - 11/08/2016)

Fix error in DocumentController. Clean housekeeping files in export

 (Pablo Vidal - 24/08/2016)

**#44268** - Bug - AWE v3.1 - AWE Maintain Engine (Aitor Ugarte - 24/08/2016)

Problems with multiple maintains and "STRINGN" type variables
When a field is "key" and the type of the variable related to it is `STRINGN`, the filter created for that maintain is always `IS NULL`, even when the variable has a value.

 (Pablo Vidal - 24/08/2016)

**#44276** - Development - AWE v3.1 (Marcos Vaquero - 25/08/2016)

Load all application parameters defined on Application Parameters screen
Fix a problem while loading these parameters. We should get not only the first page of data

 (Marcos Vaquero - 25/08/2016)

---
# **I+D Developments - August 2016**

## **I+D v1.1**

**#44114** - Bug - I+D v1.1 (Fernando Burillo - 29/07/2016)

Batchtester gets false positive results in database tests

When tests compare results of a SQL sentence with a base file if the SQL query results has less lines than the base file, and those n lines are equal to the n firsts lines of the base file it sets the test as OK which is incorrect because base tests has mores lines that are not in the result.

 (Fernando Burillo - 01/08/2016)