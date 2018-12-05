### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - January 2017**

## **AWE v3.1**

**#47664** -  Incidence - AWE v3.1 - AWE Widgets (Pablo Vidal - 08/06/2017)

Modify file download component

Change file download component for add to the download proccess a callback response with comet/streaming message when the file is downloaded.

- Modify directive to handle the streaming response

 (Pablo Javier García Mora - 09/06/2017)

**#45877** - Bug - AWE v3.1 (Kristina Sánchez - 10/01/2017)

Falta traza de error al ejecutar queryes mediante el target de la ventana.

 (Pablo Javier García Mora - 10/01/2017)

**#47753** - Development - AWE v3.1 - AWE Screen Engine (Fernando Burillo - 14/06/2017)

Set default value when loading criteria value using window target

When window is loaded and there are criteria that have their value set by the window target, it is not sent also as default value so when doing a restore the criteria is reset and it is not set with the initially loaded value.

 (Fernando Burillo - 15/06/2017)

**#47571** - Development - AWE v3.1 (David Fuentes - 01/06/2017)

Añadir opción de envío de mails por STARTTLS / SSL.

 (David Fuentes - 16/06/2017)

Añadida la opción de envío de mails con el protocolo STARTTLS y SSL, para activarlo usar la propiedad:

* mail.tls=true para el protocolo STARTTLS
* mail.ssl=true para el protocolo SSL/TLS

**#47769** - Installation - AWE v3.1 - OOV (Edurne Gordoa - 16/06/2017)

Generar un nuevo bug fixing

 (Oihane Axpe Telleriarte - 16/06/2017)

AWE V3.1.BF361 (3.1.25)

**#47804** - Bug - AWE v3.1 - AWE Screen Engine (Fernando Burillo - 20/06/2017)

Don't set default value when getting criteria value from keep-criteria

When window is loaded and there are criteria that have their value set by keep-criteria, it is is being set also the default value so when doing a restore the criteria sets this value and it is not the correct behaviour.

 (Fernando Burillo - 21/06/2017)

**#47829** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 21/06/2017)

Generate a new bug fixing

Generate a new bug fixing

 (Oihane Axpe Telleriarte - 22/06/2017)

AWE V3.1.BF363 (3.1.26)

Tarea realizada por rgil


## **AWE v3.2**

**#47574** - Bug - AWE v3.2 - AWE Services (Pablo Vidal - 01/06/2017)

Error with service change-log-level

The request parameter logLevel and logName are not take account

 (Pablo Vidal - 01/06/2017)

**#47667** - Bug - AWE v3.2 (Aitor Ugarte - 08/06/2017)

Literal Manager: After modifying a literal, the grid in the right side is not reloaded

 (Aitor Ugarte - 08/06/2017)

**#47766** - Development - AWE v3.2 (Aitor Ugarte - 16/06/2017)

Change printing engine in order to print the data the user is viewing in the screen

Nowadays it runs the query related to the grid and prints the data returned by the query. In some cases, the data of the screen and the data returned by the query could be different.

 (Aitor Ugarte - 16/06/2017)

If any application has its own printing dialog (PrnOpt.xml), it has to be modified in order to include all
the criteria of "ADVANCE" tab (this tab can be found in AWE PrnOpt.xml screen). If there is any doubt
with this impact ask Aitor Ugarte

**#47807** - Installation - AWE v3.2 - OOV (Iñigo Apraiz Romero - 20/06/2017)

AWE 3.2: Los componentes checkbox no funcionan en los grid

Crear nuevo bug fixing para AWE 3.2

 (Oihane Axpe Telleriarte - 21/06/2017)

AWE V3.2.BF362 (3.2.3)
