### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - October 2016**

## **AWE v0.0**

**#44794** - Installation - AWE v0.0 - OOV  (Pablo Javier García Mora - 11/10/2016)

Generate a new version (3.2) of AWE from 0.0 version

Copy databases from AWE 0.0 version (awealmora01, awealmsqs01 and awealmsyb01)

 (Oihane Axpe Telleriarte - 14/10/2016)

> Nueva versión de AWE 3.2 generada a partir de AWE 0.0

---

## **AWE v3.0**

**#44813** - Bug - AWE v3.0 - AWE Data Engine (Fernando Burillo - 13/10/2016)

Sql sentence syntax error when filter `IN` is not optional and list passed in variable is empty

 (Fernando Burillo - 13/10/2016)

**41380** - Bug - AWE v3.0 - AWE Widgets (Borja Unda - 12/10/2016)

The filtering in the select type criterias with several options does not work well. Filtered by value instead by label.

The options in a select type criteria with several options are being filtered by value instead by label. This makes that if the options values are defined in English and you are working in Spanish, you are not gonna be able to filter them in Spanish.

 (Andoni Gómez López - 13/10/2016)

---

## **AWE v3.1**

**#44688** - Installation - AWE v3.1 (Pablo Vidal - 04/10/2016)

Generate BF of AWE 3.1

 (Oihane Axpe Telleriarte - 04/10/2016)

> AWE 3.1 BF 346 (3.1.13)

**#44691** - Bug - AWE v3.1 (Fernando Burillo - 04/10/2016)

No se están actualizando correctamente los datos seleccionables de un select mediante un "dependency-action"

Cuando se quieren actualizar los datos seleccionables de un componente select, dependiendo del valor que tenga otro criterio, no se está lanzando la actualización cuando el criterio del que depende es un select múltiple, y le borramos el último valor para dejarlo vacío. Además cuando esta dependencia lanza una query no se esta mostrando la sentencia sql en las trazas de log del servidor.

 (Pablo Javier García Mora - 04/10/2016)

**#44805** - Development - AWE v3.1 (Aitor Ugarte - 13/10/2016)

In a query field, when transforming the value to `NUMBER_PLAIN` it always takes into account the default pattern

It is interesting allowing to define a different pattern in order to transform the value with the desired number of decimals. This is usefull when we want to print numeric components and we don't want to have duplicated columns (one for showing the data and another one which is printable).

By the way, change the wiki in order to explain how do `NUMBER` and `NUMBER_PLAIN` transformations work, and explain the kind of pattern and when to use each transformation.

 (Aitor Ugarte - 13/10/2016)

**#44921** - Development - AWE v3.1 - OOV  (Julen Palacios - 21/10/2016)

Generate a new BF

 (Oihane Axpe Telleriarte - 21/10/2016)

> Nuevo BF 347 (3.1.14) AWE 3.1

**#44932** - Bug - AWE v3.1 (Aitor Ugarte - 24/10/2016)

Include database alias to the key that stores screen restrictions into the cache

This way we can have restrictions of different databases stored in the cache and use one of them depending on the database in which we are on each session

 (Aitor Ugarte - 24/10/2016)

**#44974** - Bug - AWE v3.1 (Andoni Gómez López - 27/10/2016)

Select and suggest components are not filtering correctly numbers

 (Andoni Gómez López - 27/10/2016)

**#44937** - Development - AWE v3.1 (Fernando Burillo - 25/10/2016)

Allow access to one screen through an option when exists a restricted option to access the same screen

 (Aitor Ugarte - 27/10/2016)

**#44966** - Installation - AWE v3.1 - OOV  (Jon Barrutia - 27/10/2016)

Generate a new BF

 (Oihane Axpe Telleriarte - 28/10/2016)

> Nuevo BF 3.1.348 (3.1.15) AWE

---

## **AWE v3.2**

**#38288** - Development - AWE v3.2 - AWE Widgets (Pablo Javier García Mora - 03/04/2015)

Change jqgrid to angular ui-grid

It seems that ui-grid offers the biggest performance of all the (currently) developed grids, and it's better to work with

 (Pablo Javier García Mora - 10/10/2016)

**#44767** - Development - AWE v3.2 - AWE Widgets (Pablo Javier García Mora - 10/05/2016)

Replace jquery validation to a new validation system

 (Pablo Javier García Mora - 10/10/2016)

> Complex validations must now be entered as json structures:
>
> `validation="required {maxlength:4}"  ->  validation="{required:true,maxlength:4}"`
> `validation="{dateLE:['CalReq']}"  ->  validation="{le:{criterion:'CalReq',type:'date'}}"`
> `validation="required {dateGE:['Cal']}"  ->  validation="{required:true,ge:{criterion:'Cal',type:'date'}}"`
>
> This format allow the validations to be more standard and scalable
>
> The basic validation remains the same way:
>
>`validation="required" -> validation="required"`

See more at
[https://wiki.almis.com/awe-team/awe/wikis/validation-3.2](https://wiki.almis.com/awe-team/awe/wikis/validation-3.2)

---

# **I+D Developments - August 2016**

## **I+D v1.1**

**#44680** - Development - I+D v1.1 (Fernando Burillo - 03/10/2016)

Upgrade oracle jdbc driver library for batch tester

Oracle jdbc library 14 was used for batch tester, it doesn't work with oracle 12. Upgrade oracle jdbc library to work with oracle 12.

 (Fernando Burillo - 03/10/2016)

**#44802** - Development - I+D v1.1 (Pablo Javier García Mora - 12/10/2016)

Crear un prototipo para el "yourtoolbar" de SiempreEnBeta

Desarrollar un prototipo para la idea del "Buscador por palabras" de SiempreEnBeta aprovechando dicho desarrollo para:

- Utilizar Spring
- Usar una arquitectura de microservicios
- Utilizar un entorno que proporcione BlueMix
- Realizar un panel de control usando AWE como interfaz (problema de incompatibilidad de bbdd con el entorno BlueMix)

 (Jose Ignacio Rojo - 26/10/2016)