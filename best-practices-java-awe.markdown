### Almis Web Engine - **[Home](home)**
---

# **Buenas prácticas a la hora de desarrollar con Java + AWE**
---

## Índice

* **[Introducción](#introducci-n)**
* **[Java](#java)**
  * [Modularizar métodos](#modularizar-m-todos)
  * [Arquitectura del software](#arquitectura-del-software)
  * [Aprovechamiento de AWE y sus funcionalidades](#aprovechamiento-de-awe-y-sus-funcionalidades)
* **[XML](#xml)**

---

## Introducción

En este punto se detallan una serie de consejos para hacer el código desarrollado en Java para AWE más escalable y fácil de mantener.

## Java

### Modularizar métodos

* Utilizar la [nomenclatura estándar del código java](nomenclatura-java) y nombres descriptivos en los métodos y las variables.
* Evitar los métodos de más de 100 líneas (demasiado grandes).
* Divide y vencerás: Modularizar los métodos de cara a hacerlos más sencillos.
* Usar literales (`LocalSingleton`), enumerados y clases de constantes (p.e. `AweConstants`). Es importante guardar en estas clases de constantes únicamente identificadores, nunca textos o valores. No se deberían utilizar textos (ni parte de textos) en un método de Java.
* Evitar bucles anidados, y realizar código complejo (o lento) dentro de un bucle. Si hay algo muy complejo dentro de un bucle es mejor sacarlo a un método aparte, que pueda ser optimizado fácilmente.
* Evitar bloques else if grandes (tratar de utilizar `switch` cuando sea posible con enumerados). Si no hay más remedio que tener un método grande, separarlo en bloques de código cada uno con su comentario indicando qué hace (y si estos bloques pueden ser refactorizados en submétodos más pequeños mejor).

### Arquitectura del software

* **Nunca utilizar llamadas a los Manager**. Las clases **Controller** se definieron como API para llamar a los métodos de Java, no debería accederse a los métodos de las clases **Manager**, porque puede cambiar la manera de llamarlos y el contenido de los mismos sin informar de su cambio.
* Utilizar beans (con formatos, no sólo strings)
* Rellenar el javadoc de los métodos.
* Si se accede a una posición de una lista, comprobar antes que existe dicha posición en la lista. Lo mismo para los métodos de una variable, comprobar que la variable no es nula antes de acceder a un método (evitar null pointers).
* Evitar los substrings. Si necesitas utilizar un substring para algo vuelve a pensar cómo hacerlo, probablemente encuentres una mejor manera.
* Tratar cada una de las excepciones en lugar de poner excepciones genéricas. Es importante pasar la excepción al tratamiento (log, nueva excepción, etc) para no perder la pila de llamadas. Además ayuda el que cada tipo de excepción tenga su propio mensaje, en lugar de utilizar el mismo para todos.
* Los beans o clases de datos sólo tienen que contener getters y setters y métodos que accedan a su propio contenido. No deben tener referencias a clases externas ni interactuar con elementos externos a sí mismos. Las clases de datos irán en un paquete específico llamado `model`.
* Las clases de utilidades deberán ser genéricas y tendrán una entrada y salida definidas. No deben tener atributos propios, y deberán tener un constructor privado vacío. No pueden acceder a ningún contexto. La nomenclatura de estas clases será siempre `XxxxUtil` y generalmente serán clases estáticas o cuyos métodos estarán declarados con el modificador `static`.
* Las comparaciones deberán hacerse con métodos (`equals`, `equalsIgnoreCase`) en lugar de con comparadores de valores (==, !=, >...). Estos comparadores sólo pueden utilizarse con valores primitivos (int, float, etc).

### Aprovechamiento de AWE y sus funcionalidades

* Utilizar el paso de parámetros a los servicios Java que ofrece AWE, de esa manera tendremos los valores de los parámetros con su formato correcto, sin necesidad de hacer casteos.
* Aprovechar los nuevos métodos del `DataList` (`copyColumn`, `addColumn`, `addColumnWithOneRow`, `sort`, `mergeDataLists`, etc).
* Aprovechar los nuevos métodos del `ClientAction`.
* Aprovechar la nueva capacidad del `ServiceData` para devolver un `DataList` (`setDataList`).
* Si en java tenemos que modificar una lista de datos devuelta por AWE, es posible que el tratamiento que queremos hacer pueda ser realizado directamente en el XML de AWE (`compute`, `compound`, `union` , `join`, etc).
* NO pasar las excepciones sin más. Si se puede producir una excepción, controlarla y devolver una excepción de tipo `AWException` indicando exactamente cuál ha sido el problema, e incluyendo la excepción original.
* Intentar NO acceder a métodos internos o beans de AWE (a excepción de `ServiceData` y `DataList`, que se utilizan para el paso de información). Si es necesario el acceso a esta información, avisar a AWE para que añada métodos en los **Controller**.

## XML
* No usar `source-type="formule"` para todo. El [atributo](dependencies#source-type) `source-type="launcher"` permite recuperar el valor de un `dependency-element` y aplicarlo directamente.
* En caso de necesitar actualizar varios valores de criterios, utilizar el `server-action="update-model"` (cada columna de salida aplica el valor a un criterio).
* Aprovechar la versatilidad y facilidad de cambio de los ficheros XML para reducir las líneas de código necesarias en Java (meter todas las entradas necesarias como llamadas a varios `maintain`, en lugar de hacer un sólo `maintain` con un método que vaya llamando a distintas funciones en función de parámetros).

