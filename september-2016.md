### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - September 2016**

## **AWE v0.0**

**#44241** - Development - AWE v0.0 - AWE Widgets (Pablo Javier García Mora - 15/08/2016)

Add filters to grids

 (Pablo Javier García Mora - 28/09/2016)

---

## **AWE v3.1**

**#44416** - Bug - AWE v3.1 (Edurne Gordoa - 12/09/2016)

TimeOut web session parameters defined in an application are not used to rewrite default values.

For example, when we set a specific value for `session.timeout.idle` (Time in seconds that an user session can exist without activity), the new value is not taken into account and the session without activity expires at the default value (30 minutes). Final application users want to increase this time, because it is very short for them. See and correct why the default value is not rewritten with application specific parametrisation.

 (Pablo Vidal - 12/09/2016)

**#44384** - Bug - AWE v3.1 (Julen Palacios - 05/09/2016)

Error sorting grids with `loadall="true"`

 (Pablo Javier García Mora - 12/09/2016)

**#44467** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 13/09/2016)

Log viewer produces error in log sometimes

 (Pablo Javier García Mora - 14/09/2016)

**#44475** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 14/09/2016)

Date validation. Check the date format pattern is right

 (Pablo Javier García Mora - 14/09/2016)

**#44486** - Development - AWE v3.1 - BPE (Felipe Fukakusa - 14/09/2016)

Add a parameter that treats swift files (`.fin`) as plain text files (`.txt`)

When using the `getServerFile` method from `FileController` in order to visualize a swift file (`.fin`) a parameter is necessary so that the input file can be treated as a plain text file (`.txt`).

 (Pablo Javier García Mora - 16/09/2016)

> - Add a criteria with the content-type you want:
>
>```xml
> <criteria id="content-type" component="hidden" value="text/plain" />
>```
>
> - See `LogViw` screen from AWE for reference

**#44504** - Development - AWE v3.1 (Julen Palacios - 16/09/2016)

In tree-grids, take into account the value of the column "expanded".

 (Pablo Javier García Mora - 16/09/2016)

**#44471** - Bug - AWE v3.1 (Aitor Ugarte - 14/09/2016)

AWE is not taking into account the rounding mode defined in `def.num.rnd` property at the server

 (Pablo Javier García Mora - 16/09/2016)

**#44302** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 24/08/2016)

Add a plugin to manage files on server with AWE

 (Pablo Javier García Mora - 16/09/2016)

**#44562** - Development - AWE v3.1 - AWE Screen Engine (Pablo Vidal - 21/09/2016)

Fix css styles in file manager

 (Marco Antonio Velez-Muñoz Segura - 21/09/2016)

**#44528** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 19/09/2016)

Allow tab to be maximized

 (Pablo Javier García Mora - 22/09/2016)

> Now tab components can be maximized.
> See more at:
>
> https://wiki.almis.com/awe-team/awe/wikis/tab-and-tabcontainer#tab-attributes

**#44570** - Bug - AWE v3.1 (Aitor Ugarte - 22/09/2016)

Problems with TIME component validation and field transformations to `TIME`

- If one digit hour time is introduced in a `TIME` type component it shows a validation error: *"Please enter a valid time between 00:00:00 and 23:59:59"*
- When transforming a date field to `TIME` in a query, the result of the transormation is always 00:00:00

 (Pablo Javier García Mora - 22/09/2016)

**#44559** - Development - AWE v3.1 - OOV  (Julen Palacios - 21/09/2016)

Generate a new BF

 (Oihane Axpe Telleriarte - 23/09/2016)

> BF 3.1.345

**#44238** - Development - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 19/08/2016)

Unselect single selection grid only when clicking on the selected line

 (Pablo Javier García Mora - 23/09/2016)
