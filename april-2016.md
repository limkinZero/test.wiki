### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - April 2016**

## **AWE v1.6**

**#42799** - Incidence - AWE v1.6 (Egoitz Garay - 25/04/2016)

Remove all svn:mergeinfo properties from files and folders that do not need it.

 (Egoitz Garay - 25/04/2016)

---

## **AWE v3.0**

**#42559** - Development - AWE v3.0 - AWE Widgets (Fernando Burillo - 04/04/2016)

Add missing numeric validations

Add validation for numeric inputs like "lower than" or "lower or equal than".

 (Pablo Javier García Mora - 04/04/2016)

> Added numeric validations. See more at:
>
> https://git.almis.com/awe-team/awe/wikis/validation#validation-types

**#41795** - Development - AWE v3.0 - AWE Widgets (Borja Unda - 26/01/2016)

New validation for see if a number is a multiple of another.

 (Pablo Javier García Mora - 04/04/2016)

> Added mod validation. See more at:
>
> https://git.almis.com/awe-team/awe/wikis/validation#validation-types

**#42564** - Installation - AWE v3.0 (Fernando Burillo - 04/04/2016)

Generate new bug fixing of AWE 3.0

 (Ruben Gil - 04/04/2016)

> Generated AWE V3.0.BF329 (3.0.20).

**#42680** - Development - AWE v3.0 - AWE Data Engine (Fernando Burillo - 13/04/2016)

Use the formatted string value in numeric fields with a transform
When having a numeric field in a query with a transform the CellData that represents this field is transformed to a String type CellData. Instead of that use the "string value" field of the CellData to keep the formatted numeric and also keep the numeric type (Double, Long, Integer, etc) of the CellData.

 (Fernando Burillo - 14/04/2016)

**#42681** - Development - AWE v3.0 - AWE Document Engine (Fernando Burillo - 13/04/2016)

Format numeric types when printing from window
When executing the generic print the numeric types are not formatted in the selected types that are available in the printing dialog.

 (Fernando Burillo - 14/04/2016)

**#42792** - Installation - AWE v3.0 (Fernando Burillo - 25/04/2016)

Get the latest BF of ADE

 (Ruben Gil - 25/04/2016)

> Updated to ADE V1.0.BF13 (1.0.14).

**#42793** - Installation - AWE v3.0 (Fernando Burillo - 25/04/2016)

Generate new bug fixing of AWE 3.0

 (Ruben Gil - 26/04/2016)

> Generated AWE V3.0.BF332 (3.0.22).

---

## **AWE v3.1**

**#42553** - Installation - AWE v3.1 (Marcos Vaquero - 01/04/2016)

Generate new bug fixing of AWE 3.1

 (Ruben Gil - 04/04/2016)

> Generated AWE V3.1.BF328 (3.1.5).

**#42575** - Development - AWE v3.1 (Marcos Vaquero - 04/04/2016)

Trim retrieved values in queries before translate them

 (Marcos Vaquero - 04/04/2016)

**#42572** - Development - AWE v3.1 - AWE Data Engine (Marcos Vaquero - 05/04/2016)

Add management of CLOB types in Queries

 (Jorge Almarza - 05/04/2016)

**#42574** - Development - AWE v3.1 - AWE Data Engine (Pablo Javier García Mora - 05/04/2016)

Add a new attribute and property to set the database owner

 (Pablo Vidal - 05/04/2016)

> Update sch files in your project

> Add new property to database.properties
> ```
> ################################################
> # Default schema of tables
> ################################################
> var.dbs.sch=
> ```
> This property is used to set schema owner of table in SQL DDL

**#42579** - Bug - AWE v3.1 - Generic Screens (Pablo Javier García Mora - 05/04/2016)

Change the criteria names on Profile screen to CrtXXX

Because when you go from User screen to Profile screen with more than one row selected, the application shows an error

 (Pablo Vidal - 05/04/2016)

**#42581** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 05/04/2016)

Reset and restore functionalities are not working on treegrid

 (Pablo Javier García Mora - 07/04/2016)

**#42580** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 05/04/2016)

Initial dependencies on treegrid are not working

 (Pablo Javier García Mora - 07/04/2016)

**#42603** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 07/04/2016)

Add a new action to allow updating a line in a grid

 (Pablo Javier García Mora - 07/04/2016)

> Added a new grid action from server: update-row
>
> See more at:
> https://git.almis.com/awe-team/awe/wikis/actions#grid-actions

**#42599** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 07/04/2016)

Add a new action to allow copying a line in a grid instead of adding an empty one

 (Pablo Javier García Mora - 07/04/2016)

> Added some client actions to copy row lines. See more at:
>
> https://git.almis.com/awe-team/awe/wikis/actions#component

**#42617** - Installation - AWE v3.1 - OOV  (Josune Bikuna - 08/04/2016)
Generate a new BF of AWE 3.1
 (Ruben Gil - 08/04/2016)

> Generated AWE V3.1.BF330 (3.1.6).

**#42636** - Bug - AWE v3.1 (Andoni Gómez López - 11/04/2016)

Login error with HSQL module

`Message: " usuario no tiene privilegios suficientes o objeto no encontrado: OPEPAS "`

Maybe the script structure is outdated.

 (David Fuentes - 12/04/2016)

> The script was outdated.

**#42892** - Development - AWE v3.1 (Marcos Vaquero - 28/04/2016)

Fix javascript problem while loading null values on different components

 (Marcos Vaquero - 29/04/2016)
