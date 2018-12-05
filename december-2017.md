### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - December 2017**

## **AWE v3.1**

**#48956** - Bug - AWE v3.1 - AWE Document Engine (Jon Barrutia - 17/10/2017)

Bad document name when printint a report in PDF and EXCEL formats.

The generated document has .PDF.XLS extension.

(Aitor Ugarte - 04/12/2017)

> Nothing was done. The problem was in ADE and has been solved in task #49780

**#49806** - Bug - AWE v3.1 (Aitor Ugarte - 05/12/2017)

SQL extractor engine does not work correctly for SQL server

If we configure an user in "write" mode because we want to allow him/her to make other sentences than select and we try to make an update sentence the following error is shown:

```
Database message
SQL error: La instrucción no devolvió un conjunto de resultados.
```

(Aitor Ugarte - 05/12/2017)

**#49884** - Bug - AWE v3.1 (Aitor Ugarte - 12/12/2017)

The action "disable-dependencies" does not work ok

This error has been detected with a radio button. If we have a value checked in the radio button, we launch a `disable-dependencies` + `restore` + `enable-dependencies` actions and check again the same value in the radio button, the dependencies associated to this radio button are not launched

(Pablo Javier García Mora - 12/12/2017)

**#49865** - Installation - AWE v3.1 (Aitor Ugarte - 12/12/2017)

Get the latest bug fixing of ADE 1.0

(Oihane Axpe Telleriarte - 12/12/2017)

> ADE V1.0.BF21 (1.0.21)

**#49851** - Development - AWE v3.1 (Kristina Sánchez - 11/12/2017)

Cambiar literales del SQL extractor

El campo donde va la query se llama "Select" en inglés y "Seleccione" en español y "Sélectionnez" en fraccés.

Cambiarlo por "Query" en inglés, "Consulta" en español y ""Requête"" en francés."

(Ander Rementería Echeverría - 13/12/2017)

> En la versión 4.0 no se han hecho los cambios porque los literales no están traducidos a ingles y el fichero de francés no existe.

**#49866** - Installation - AWE v3.1 - OOV (Aitor Ugarte - 12/12/2017)

Generate new bug fixing

(Oihane Axpe Telleriarte - 13/12/2017)

> AWE V3.1.BF375 (3.1.35)

**#49893** - Development - AWE v3.1 (Fernando Burillo - 12/12/2017)

Panel's margins inside tab containers are not set properly

(Fernando Burillo - 13/12/2017)

**#49933** - Bug - AWE v3.1 - AWE AngularJS engine (Fernando Burillo - 14/12/2017)

Select multiple in column is not working properly

When adding elements to a select multiple of a column only keeps the latest element added.

(Fernando Burillo - 15/12/2017)
