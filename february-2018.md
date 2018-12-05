### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - February 2018**

## **AWE v3.1**

**#50423** - Bug - AWE v3.1 (Borja Unda - 01/02/2018)

Fix new themes styles for Internet Explorer

 (Borja Unda - 01/02/2018)

**#50440** - Development - AWE v3.1 (Aitor Ugarte - 02/02/2018)

Add new action `update-model-no-cancel`

This actions will do the same `update-model` does, but without cancelling the stack when the query returns a warning/error

 (Aitor Ugarte - 02/02/2018)

**#50450** - Bug - AWE v3.1 - AWE Configuration (Pablo Javier García Mora - 03/02/2018)

Change the enumerated map from element singleton to make it thread safe

To avoid thread deadlocks

 (Pablo Javier García Mora - 03/02/2018)

**#50451** - Development - AWE v3.1 - AWE Screen Engine (Pablo Javier García Mora - 03/02/2018)

Try to avoid include loops

 (Pablo Javier García Mora - 03/02/2018)

**#50458** - Bug - AWE v3.1 (Pablo Javier García Mora - 05/02/2018)

Update grid buttons identifier to make them grid id dependant

 (Pablo Javier García Mora - 05/02/2018)

> In selenium tests make these replacements:
> ```
> - #grid-row-cancel to .grid-row-cancel
> - #grid-row-save to .grid-row-save
> - id=grid-row-save to css=.grid-row-save
> - id=grid-row-cancel to css=.grid-row-cancel
> ```

**#50472** - Bug - AWE v3.1 - AWE Maintain Engine (Pablo Javier García Mora - 05/02/2018)

Define autocommit before generating multiple maintain queries to avoid rollback error

 (Pablo Javier García Mora - 05/02/2018)

**#50483** - Development - AWE v3.1 (Ander Idoyaga Biain - 02/02/2018)

Creation of criteria number of options property

Currently the grid pagination and the number of options of a criteria are restricted by the property "var.def.rpp". Create a property to define the number of options of a criteria. If this property is not defined, grid pagination property (`var.def.rpp`) has to be used.

 (Ander Idoyaga Biain - 06/02/2018)

**#50485** - Bug - AWE v3.1 - AWE Configuration (Pablo Javier García Mora - 06/02/2018)

Fix issue when loading local files when paths are empty

 (Pablo Javier García Mora - 06/02/2018)

**#50499** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 07/02/2018)

Generate a new bug fixing

 (Oihane Axpe Telleriarte - 08/02/2018)

> AWE V3.1.BF384 (3.1.42)

**#50610** - Bug - AWE v3.1 - AWE Data Engine (Kristina Sánchez - 16/02/2018)

Totalized are not working with compound elements.

 (Kristina Sánchez - 16/02/2018)

**#50683** - Development - AWE v3.1 - OOV - AWE Document Engine (Fernando Burillo - 22/02/2018)

Context parameter "component" can not be used when getting grid printing data

When printing a window if the "component" context parameter is used in method to retrieve grid data is used, it doesn't get the proper value when launched by the printing treatment.

 (Aitor Ugarte - 23/02/2018)

**#50694** - Documentation - AWE v3.1 (Aitor Ugarte - 23/02/2018)

Make a document that explains how to use Web development tools for AWE projects

 (Aitor Ugarte - 23/02/2018)

**#50696** - Installation - AWE v3.1 (Fernando Burillo - 23/02/2018)

Generate new bug fixing of AWE 3.1

 (Oihane Axpe Telleriarte - 23/02/2018)

> AWE V3.1.BF386 (3.1.43)

**#50723** - Development - AWE v3.1 (David Calleja - 27/02/2018)

Es necesario crear una nueva acción de botón para permitir redireccionar enlaces en otra pestaña.

 (Pablo Javier García Mora - 27/02/2018)

> * Created new client-action: `server-window`, which calls a server action in a new tab (or window)

## **AWE v3.2**

**#50591** - Installation - AWE v3.2 (Pablo Vidal - 16/02/2018)

New BF of AWE 3.2

 (Oihane Axpe Telleriarte - 16/02/2018)

> AWE 3.2.BF385 (3.2.9)