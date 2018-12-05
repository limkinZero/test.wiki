### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - September 2017**

## **AWE v3.1**

**#48789** - Development - AWE v3.1 - AWE Screen Engine (Fernando Burillo - 20/09/2017)

New action to set as "canceled" or "suppressed" a row in a not editable grid

It is required an action to mark as "canceled" or "suppressed" a row in a not editable grid like it is done with the `send-operations` grid.

 (Fernando Burillo - 20/09/2017)

> Added `cancel-row` action.

**#48719** - Development - AWE v3.1 - AWE Data Engine (Pablo Vidal - 13/09/2017)

Add bubble charts in AWE

 (Jorge Bellón Climent - 20/09/2017)

**#48797** - Bug - AWE v3.1 - AWE Screen Engine (Fernando Burillo - 20/09/2017)

Keep-criteria value are not loaded properly

When navigating to a "keep-criteria" window from a window that has an element with the same identificator the value for that element is not loaded properly.

 (Fernando Burillo - 21/09/2017)

**#48788]** - Bug - AWE v3.1 - AWE Screen Engine (Fernando Burillo - 20/09/2017)

Suggest criteria with strict "false" is not working properly

When a suggest criteria is not strict it doesn't keep the "not suggested" value that is typed when any value is suggested. It only works when the suggest query doesn't retrieve any value.

 (Fernando Burillo - 21/09/2017)

**#48815** - Bug - AWE v3.1 - OOV - AWE Screen Engine (Fernando Burillo - 21/09/2017)

Validation is not set by initial dependency

When a validation is set by an initial dependency in window loading, if the criteria has more validation defined and set by `initValidation` the validation defined by the dependency is already assigned and it is removed.

 (Fernando Burillo - 21/09/2017)

**#48822** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 22/09/2017)

Generate a new bug fixing

 (Oihane Axpe Telleriarte - 22/09/2017)

> AWE 3.1.BF367(3.1.29)

**#48754** - Bug - AWE v3.1 - AWE Security (Pablo Javier García Mora - 15/09/2017)

Change the *client-start* service checkpoint location to allow define token on settings

To avoid using a Cookie to set the token value

 (Pablo Javier García Mora - 27/09/2017)

## **AWE v3.2**

**#48505** - Bug - AWE v3.2 (Aitor Ugarte - 28/08/2017)

`update-model` is not working with numeric criteria

It seems it is trying to update the "selected" with an array an the criterion is not correctly updated

 (Jorge Bellón Climent - 01/09/2017)

**#48578** - Settings - AWE v3.2 (Iñigo Apraiz Romero - 01/09/2017)

Crear nuevo bug fixing para AWE 3.2

 (Oihane Axpe Telleriarte - 01/09/2017)

> AWE V3.2.BF366 (3.2.4)

**#48567** - Bug - AWE v3.2 (Aitor Ugarte - 31/08/2017)

Reset is not working for tabcontainers

If we try to executea reset action in which the target is a tabcontainer, the action is executed but the content of the tabcontainer is not reseted

 (Jorge Bellón Climent - 05/09/2017)

**#48675** - Bug - AWE v3.2 (Isaac Serna Gómez - 11/09/2017)

When a file is being editing in a Grid disappears if a column is ordered

"Cancel" and "Save row" buttons doesn't work after ordered the column and can't be hidden.

 (Jorge Bellón Climent - 11/09/2017)

**#48807** - Development - AWE v3.2 (David Fuentes - 21/09/2017)

In grids with multiselect, allow delete-row action to delete all the selected files at once.

 (David Fuentes - 21/09/2017)

**#48836** - Development - AWE v3.2 (David Fuentes - 22/09/2017)

Add a client-action to copy selected rows of a grid to the clipboard.

 (Jorge Bellón Climent - 26/09/2017)

**#48947** - Development - AWE v3.2 (David Fuentes - 28/09/2017)

Add a got-to-page element for grids.

 (Jorge Bellón Climent - 28/09/2017)