![logo_almis](images/logo_almis.png)
# **Almis Web Engine**

* **[AWE V4.0.0 documentation](https://github.com/limkinZero/test/tree/master/wiki/awe-4.0.0/readme.md)**
* **[AWE V4.0.1 documentation](https://git.almis.com/awe-team/awe/blob/awe-4.0.1/readme.md)**
* **[Guía de desarrollo con AWE 4.0 y Spring](Guia-de-desarrollo-con-AWE-4.0-y-Spring)**

## Table of Contents

* **[Introduction (3.2 and below)](#introduction)**
  * [Purpose](#purpose)
  * [Architecture (3.2 and below)](#architecture)
  * [Frameworks](#frameworks)
  * [Requirements](requirements)
* **[Installation (3.2 and below)](installation)**
  * [Optimization](installation#optimization)
* **[Guides (3.2 and below)](guides)**
  * [Configuration guide](configuration-guide)
  * [Basic application developer guide](basic-developer-guide)
  * [Advanced application developer guide](advanced-developer-guide)
  * [Developer tools](developer-tools)
  * [Selenium tests guide](selenium-tests-guide)
  * [Scheduler guide](scheduler-guide)
  * [Printing engine guide](print-guide)
  * [Debugging guide](debugging-guide)
* **Otros (esp)**
  * [Nomenclatura del código Java](nomenclatura-java)
  * [Buenas prácticas a la hora de desarrollar en Java + AWE](best-practices-java-awe)
* **Developments**
  * [October-November 2018](october-november-2018)
  * [July-September 2018](july-september-2018)
  * [June 2018](june-2018)
  * [May 2018](may-2018)
  * [April 2018](april-2018)
  * [March 2018](march-2018)
  * [February 2018](february-2018)
  * [January 2018](january-2018)
  * [2017](developments-2017)
  * [2016](developments-2016)
* **AWE Changelog**
  * [AWE 3.0](awe-3.0-changelog)
  * [AWE 3.1](awe-3.1-changelog)
  * [AWE 3.2](awe-3.2-changelog)
* **Migration guides**
  * [AWE 3.2](awe-3.2-migration-guide)
* **[Roadmap](awe-roadmap)**

---

# Introduction

## Purpose

AWE is an engine created to help software companies in overcoming the problems they usually face:

* Large development team implies **huge training costs** on new technologies and losing focus on business logic.
* **Need of migration** instead of rebuild old applications from scratch.
* Techonology evolution is accelerating and we need **stable process of development**.

## Architecture

### Physical architecture

Web applications developed with AWE can be deployed in many different environments depending on business requirements: in any different application server with J2EE.

With Ehcache framework, decentralized architecture is allowed. It also provides scalibility in multi node servers and clusters. In addition, applications can be integrated with cloud services like Amazon or Azure.

Connectors with main database engines, with some messaging servers, for example ActiveMQ and MQSeries, print servers or mail servers are available in AWE. About login process, it can be executed against active directory.

Talking about client side, using CSS3 media queries and libraries like Bootstrap allow us to generate responsive applications.

Summarizing, AWE-based applications can be easily and quickly adapted to the environment.

![Physical architecture](images/Arquitectura_f%C3%ADsica.png)

### Communications architecture

AWE uses Spring websockets to adapt the communication between browser and server side. Every message between them follows JSON format.


```mermaid
graph TB
    id1[Server]--streaming + AJAX-->id2("Client1 (laptop)")
    id1[Server]--websocket + AJAX-->id3("Client2 (mobile)")
    id1[Server]--websocket + AJAX-->id4("Client3 (desktop computer)")
    id1[Server]--websocket + AJAX -->id5("Client4 (laptop)")
    style id1 fill:#f9f,stroke:#333,stroke-width:4px
```

A bidirectional communication is established so the server not only responds to requests from clients, it also sends data to connected clients at any time.  

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Note over Client,Server: AJAX communication
    Client->>+Server: Request data
    Note right of Server: Manage request
    Server-->>-Client: Server response (action list)
    Note over Client,Server: Comet/Websocket communication
    Client->>Server: Open connection
    Note right of Server: Retrieved data to <br/>broadcast...
    Server-->>Client: Broadcasted data (action list)
    Client->>Server: Close connection
```

### Client architecture

Client-side is based on a typical Angular architecture: actually MVW (Model View Whatever).

The **View** is implemented by some HTML templates provided by the server. These templates depends on the components  belonging to the window we want to show.

The user interacts with the view and the Angular controller is responsible for updating the model with the results of this user action. The server can also modify the model as a result of a request. When Angular.js detects any change in the model, it updates the view to show this change.

Requests to the server are made by 'server-actions'. Each one returns one or more 'client-action' related to the components of the window.

All components generated by AWE windows are managed by complex Angular.js directives (composed of one or more subdirectives) where plugins developed in Angular.js can be encapsulated in.

When the application starts or a new language is selected, a new language package is downloaded and all texts in the application are updated inmmediatly.

![Untitled (1)](images/Untitled__1_.png)

### Server architecture

The main characteristic of server-side architecture is being a multilayer architecture over MVC standard. The aim of the AWE engine is to create modular applications allowing quick and easy changes.

The controller layer manages business logic. It handles requests from the clients by redirecting them to the service layer, where are managed by the corresponding engine:

* Screen engine: It generates JavaScript source code and CSS files from the XML screen file. It also manages screen actions.

* Data engine: Access to external systems to retrieve information.

* Maintain engine: Manages request to execute many different process: database queries, email delivery or report generations.

* Security engine: It is a layer between the model and controller layers, where requests are managed in order to provide security services against the most common attacks: SQl injection, XSS, etc.

* Document engine: Generates reports by using Jasper library.

![Arquitectura Lógica Servidor](images/Arquitectura_L%C3%B3gica_Servidor.png)

## Frameworks

AWE was been developed using different open source modules to implement different functionalities.

Due to being separated in different modules, it is very easy to change any of them for newer versions or different libraries.
