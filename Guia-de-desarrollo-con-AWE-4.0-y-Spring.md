### Almis Web Engine - **[Home](home)**
---

# **Guía de desarrollo con AWE 4.0 y Spring**

- Seguir la guía de [buenas prácticas de desarrollo con AWE.](best-practices-java-awe) excepto la parte de los **Controllers** y los **Managers** y las partes específicas de AWE que han cambiado, como el uso de los **Singletons** y de los métodos de **DataList** (que pasan a estar en `DataListUtil`).

- Los **Controller** dejan de existir (al menos como los usábamos) y los **Manager** se convierten en los nuevos **Service** y actuarán de interfaz.

- Todos los servicios Java deben invocar únicamente a clases que se encuentren en el paquete service (`XxxxService`).

- Todas las clases de servicio (antiguos Manager) comenzarán con `@Service` y se nombrarán como `XxxxService`.

- Para acceder a los literales, properties, request, etc se extenderán las clases `@Service` de la clase `ServiceConfig` de __AWE__, que ofrece métodos para ello.

- No habrá clases Singleton (no son necesarios). Los propios beans de Spring funcionan por defecto como singleton.

- Las configuraciones deberán ir en una clase que tenga anotación `@Configuration`.
En estas clases se definirán los beans específicos de dicha clase.

- _AWE 4.0_ provee acceso a servicios REST. No es necesario generar clientes REST.

- Se podrán desarrollar clases de ayuda al procesamiento de los siguientes tipos:

  - `XxxxProcessor`: Serán de tipo `@Component`, pueden extender de `ServiceConfig`.

  - `XxxxBuilder`: Sirven para construir estructuras de Beans complejas. Se invocan con `new` y no acceden al contexto de Spring (no se puede hacer `@Autowired` ni extender de `ServiceConfig`). Deberán seguir un diseño fluido (los setters deberán devolver el propio builder).
  - `XxxxDAO` : Clases de acceso a datos. Son de tipo `@Repository` y sólo pueden tener métodos que accedan a la base de datos y devuelvan el resultado. Los resultados que se devuelvan deben ir asociados a beans que correspondan con el modelo. Por ejemplo, un select sobre una tabla de Ordenes debe devolver un objeto Orden o una lista de objetos Orden.

