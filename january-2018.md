### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - January 2018**

## **AWE v3.1**


**#50073** - Development - AWE v3.1 (Pablo Javier García Mora - 08/01/2018)

Add a method to the API to allow launching a maintain target with a connection alias

(Pablo Javier García Mora - 08/01/2018)

**#50085** - Development - AWE v3.1 (Aitor Ugarte - 09/01/2018)

Add the option to set a "reply-to" in the e-mail engine

This is necessary because there are some cases in which it is not possible to define an e-mail server for each user. In these cases, the e-mails are sent by the user that is authenticated in the e-mail server, but when replaying the e-mail has to be replied to the session user that has sent the mail. This has to be configurable by application (in a property) and for each e-mail server that is defined in DDBB.

(Aitor Ugarte - 09/01/2018)

**#50087** - Installation - AWE v3.1 - OOV (Edurne Gordoa - 09/01/2018)

Generar un nuevo bug fixing

(Oihane Axpe Telleriarte - 09/01/2018)

> AWE V3.1.BF376 (3.1.36)

**#50038** - Bug - AWE v3.1 (Aitor Ugarte - 02/01/2018)

Fix the following locals

1.- (EN) `Tools->System Options` change by `Tools->System options`

2.- (FR) `Outils->Opciones del sistem` change by `Outils->Options du système`

3.- (FR) En la ventana `Outils->Options du système`, la columna `De change` change by `Devise`

4.- (FR) The `logout` option should be `Déconnexion`, as it is shown in the text of the login screen

5.- (FR) `Confirmation d'effacement` change by `Confirmation de suppression` 

`Données sélectionnées vont être effacées. Etes-vous d'accord?` change by `Les données sélectionnées vont être effacées. Êtes-vous d'accord?`

6.- (FR) `Deal correctement realisée. L'opération de maintenence faite correctement` change by `Opération réalisée correctement. L'opération de maintenance a été faite correctement`

7.- (FR) `Confirmatión de la modificatión` change by `Confirmation de la modification`

`Données modifiées vont être sauvegardées. Etes vous d'accord?` change by `Les données modifiées vont être sauvegardées. Êtes-vous d'accord?`

(Aitor Ugarte - 10/01/2018)

> Los dos primeros puntos corresponden a literales de ALU por lo que se corregirán en dicha utilidad

**#50128** - Bug - AWE v3.1 (Aitor Ugarte - 11/01/2018)

Selector do not work correctly

When filling a select column using "compound" element, it seems the value is correctly loaded in each cell but if we run a validation action it says the cell is empty.

(Pablo Javier García Mora - 11/01/2018)

> Selector behaviour has been reverted to June 2017. Check if all selector inside dialogs are working properly

**#50134** - Installation - AWE v3.1 - OOV (Edurne Gordoa - 11/01/2018)

Generar un nuevo bug fixing

(Oihane Axpe Telleriarte - 11/01/2018)

> AWE V3.1.BF377 (3.1.37)

**#50169** - Bug - AWE v3.1 (Pablo Javier García Mora - 15/01/2018)

There is an error sending 0 values from a column to the server

They are sent as null values

(Pablo Javier García Mora - 15/01/2018)

**#50175** - Installation - AWE v3.1 - OOV (Aitor Ugarte - 15/01/2018)

Generate new buf fixing of AWE 3.1

(Oihane Axpe Telleriarte - 15/01/2018)

> AWE V3.1.BF378 (3.1.38)

**#50203** - Development - AWE v3.1 (Alvaro Saavedra García del Rio - 16/01/2018)

Crear método AWE launchMaintain con opción a dejar conexión abierta

(David Fuentes - 16/01/2018)

**#47816** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 21/06/2017)

Fix the file download at file uploader

(Pablo Javier García Mora - 19/01/2018)

**#28349** - Development - AWE v3.1 - ALM - AWE Maintain Engine (Pablo Javier García Mora - 19/01/2018)

Allow including maintain target elements from another maintain target

Something like:

```xml
<target name='lalala'>
  <include target='other'/>
</target>
<target name='other'>
  <insert ...>
  <update ...>
  <serve ...>
</target>
```

(Pablo Javier García Mora - 22/01/2018)

> New tag added for maintains: include-target
>
> See more at:
>
> https://git.almis.com/awe-team/awe/wikis/maintain-definition#include-target

**#45651** - Bug - AWE v3.1 - Generic Screens (Pablo Javier García Mora - 23/01/2018)

Restriction file in profile and user screens must show all utilities restriction files instead of current one

(Pablo Javier García Mora - 23/01/2018)

**#45650** - Bug - AWE v3.1 - Generic Screens (Pablo Javier García Mora - 23/01/2018)

Screen selector in user and profiles must show option name instead of screen name

(Pablo Javier García Mora - 23/01/2018)

**#50311** - Development - AWE v3.1 (Aitor Ugarte - 25/01/2018)

Reply-to does not work of when sending mails

If we configure a mail server with "reply-to" authentication mode, it should overwrite the "from" of the e-mail, setting as "from" the mail address configured in the mail server. In the other hand, allow defining port number when creating mail servers from the application

(Aitor Ugarte - 25/01/2018)

**#50314** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 25/01/2018)

Generate a new bug fixing

(Oihane Axpe Telleriarte - 26/01/2018)

> AWE V3.1.BF381 (3.1.39)
> AWE 3.1.BF382 (3.1.40)

**#50356** - Development - AWE v3.1 (David Fuentes - 26/01/2018)

Añadir una clase que analice el uso de las queries y mantenimientos lanzados desde AWE.

(David Fuentes - 26/01/2018)

**#50410** - Installation - AWE v3.1 (Edurne Gordoa - 31/01/2018)

Get the last ADE V1.0 bug fixing

(Oihane Axpe Telleriarte - 31/01/2018)

> ADE 1.0.BF22 (1.0.22)

**#50399** - Installation - AWE v3.1 - OOV (Edurne Gordoa - 31/01/2018)

Generar un nuevo bug fixing

(Oihane Axpe Telleriarte - 31/01/2018)

> AWE 3.1.BF383 (3.1.41)

## **AWE v3.2**

**#50210** - Settings - AWE v3.2 (Iñigo Apraiz Romero - 17/01/2018)

Generate new BF in AWE V3.2

(Oihane Axpe Telleriarte - 17/01/2018)

> AWE V3.2.BF379 (3.2.7)

**#50282** - Installation - AWE v3.2 (Iñigo Apraiz Romero - 23/01/2018)

Generate new BF in AWE V3.2

(Oihane Axpe Telleriarte - 23/01/2018)

> AWE V3.2.BF380 (3.2.8)

**#50232** - Bug - AWE v3.2 - AWE Data Engine (Pablo Vidal - 24/01/2018)

Error in server action unique. The action does nothing.

Check de window SitNew for testing the following dependency:

```xml
<criteria label="PARAMETER_NAME" id="Nam" component="text" variable="Nam" validation="required" style="col-xs-12 col-sm-6 col-lg 4">
  <dependency source-type="action" target-type="validate" initial="true" server-action="unique" target-action="SitNamUni">
    <dependency-element id="Nam" />
  </dependency>
</criteria>
```

(Pablo Javier García Mora - 24/01/2018)

> Dependency wasn't defined right. The working dependency is the following:
> ```xml
> <dependency source-type="action" initial="true">
>   <dependency-element id="Nam" />
>   <dependency-action type="server" server-action="unique" target-action="SitNamUni" target="Nam"/>
> </dependency>
> ```
>
> It has been fixed on the screen SitNew
