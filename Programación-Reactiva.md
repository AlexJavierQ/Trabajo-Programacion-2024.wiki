#  _-¿Qué es la Programación Reactiva?-_
 La programación reactiva es un enfoque en el desarrollo de software que se centra en trabajar con flujos de datos, ya sean finitos o infinitos, de manera asíncrona. Esto significa que se manejan datos que pueden cambiar con el tiempo debido a eventos, interacciones del usuario u otras fuentes.

 En lugar de bloquear la ejecución de operaciones hasta que se completen, la programación reactiva se destaca por ser no bloqueante. Esto implica que las operaciones no esperan activamente su finalización antes de pasar a la siguiente tarea. En cambio, aprovecha la asincronía para permitir que la aplicación siga ejecutándose y responda a eventos mientras otras operaciones se procesan en segundo plano.

 La Programación Reactiva utiliza conceptos como observables y observadores. Los observables representan secuencias de eventos o valores que pueden ocurrir en el tiempo, y los observadores reaccionan ante estos eventos. En resumen, la programación reactiva facilita el manejo eficiente de flujos de datos cambiantes en aplicaciones, permitiendo una respuesta rápida a eventos sin bloquear el flujo principal del programa.

***
# _-Patrón Observer-_
En el contexto de la Programación Reactiva, existe un patrón de diseño crucial conocido como el patrón de Observador. Este patrón se basa en dos tipos de objetos: el sujeto observable y los observadores. El sujeto observable mantiene una lista de suscriptores, mientras que los observadores son aquellos que se suscriben y se pueden desuscribir del sujeto para recibir información relevante.

Este patrón es esencial en la programación reactiva, donde el flujo de datos está constantemente cambiando, y los observadores necesitan reaccionar de manera oportuna a estos cambios. El sujeto observable actúa como una fuente de datos que notifica a sus observadores sobre cualquier modificación, permitiéndoles tomar medidas correspondientes. En resumen, el patrón de Observador facilita la comunicación eficiente entre diferentes partes de un sistema reactivo al permitir que los observadores respondan dinámicamente a las actualizaciones en el flujo de datos.
***
# _-Ventajas y Desventajas de la Programación Reactiva-_

## **_Ventajas_**
> 1. **_Optimización de Recursos y Escalabilidad:_** La programación reactiva permite utilizar eficientemente los recursos y escalar fácilmente, facilitando el crecimiento de las aplicaciones y reduciendo los costos computacionales.

> 2. **_Mejora de la Disponibilidad:_** Los sistemas basados en programación reactiva tienden a minimizar el tiempo de respuesta y mejorar el rendimiento, ofreciendo una mejor experiencia para los usuarios.

> 3. **_Respuesta Ágil:_** Diseñada para responder rápidamente a las solicitudes del usuario, la programación reactiva contribuye a mejorar la satisfacción del usuario al proporcionar respuestas ágiles.

> 4. **_Facilita la Programación Concurrente:_** Facilita la creación de aplicaciones concurrentes, mejorando el rendimiento y la experiencia del usuario al permitir la ejecución de múltiples tareas de manera eficiente.

## **_Desventajas_**

> 1. **_Complicaciones en la Legibilidad del Código:_** El enfoque de programación reactiva puede afectar la legibilidad del código y hacerlo más difícil de mantener y depurar, lo que puede representar un obstáculo para los desarrolladores en términos de comprensión y mantenimiento del código fuente.

> 2. **_Mayor complejidad:_** La programación reactiva puede ser más compleja que otras formas de programación, dificultando la comprensión y el mantenimiento del código, lo que representa un desafío para los desarrolladores al aprender y dominar este enfoque.

> 3. **_Escasez de Soporte:_** Existen menos bibliotecas reactivas en comparación con tecnologías más establecidas, lo que puede complicar la integración de la programación reactiva en ciertos proyectos y limitar las opciones disponibles.

***

# _-Manifiesto Reactivo: Principios Fundamentales de los Sistemas Reactivos-_
> ## **_Responsivos:_**

> * La capacidad de responder de manera rápida y consistente a solicitudes y eventos es esencial. El sistema debe ser ágil en el manejo de cambios, proporcionando una experiencia de usuario eficiente y sin demoras notables.

> ## **_Resilientes:_**

> * La resiliencia se convierte en una piedra angular, exigiendo que el sistema tenga la capacidad de recuperarse robustamente de fallos y errores. Los Sistemas Reactivos deben ser diseñados para anticipar y gestionar eficazmente situaciones adversas, garantizando la continuidad del funcionamiento incluso en condiciones desafiantes.

> ## **_Elásticos:_**

> * La elasticidad se vuelve crucial para adaptarse a la carga de trabajo. Los sistemas deben tener la capacidad de escalar dinámicamente, aprovechando recursos adicionales cuando la demanda aumenta y liberando recursos cuando la carga disminuye. Esta flexibilidad contribuye a la eficiencia y la optimización de recursos en entornos variables.

En resumen, el Manifiesto Reactivo establece estos principios fundamentales como guías para el desarrollo de Sistemas Reactivos, destacando la importancia de la responsividad, resiliencia y elasticidad para crear sistemas robustos, eficientes y capaces de enfrentar desafíos dinámicos.

***

# _FRAMEWORKS REACTIVOS_
## **_¿Qué es un Framework?_**
Un framework es un conjunto integral de herramientas, bibliotecas y convenciones que proporciona una estructura organizativa y funcional para facilitar el desarrollo de software. Este conjunto ofrece abstracciones para tareas comunes, fomenta la reutilización de código, establece convenciones sobre configuración, proporciona una estructura organizativa y agiliza el desarrollo rápido de aplicaciones.
## **_Frameworks y Librerías Reactivas:_**

* **_React:_**
>  _**Descripción:**_ Librería de JavaScript para desarrollar interfaces de usuario. Enfoca su diseño en componentes y tiene como objetivo crear interfaces declarativas y fácilmente escalables.

* **_Angular:_**

> **_Descripción:_** Framework de JavaScript dedicado a construir aplicaciones web y móviles. Utiliza el patrón de diseño de componentes y se centra en el desarrollo de aplicaciones escalables y de fácil mantenimiento.

* **_Vue.js:_**

>  **_Descripción:_** Framework de JavaScript diseñado para construir interfaces de usuario. Basándose en el patrón de diseño de componentes, se enfoca en la creación de interfaces reactivas y escalables.

* **_Cycle.js:_**

> **_Descripción:_** Framework reactivo para construir aplicaciones de interfaz de usuario en JavaScript. Pone énfasis en la arquitectura basada en componentes y en la reactividad para gestionar flujos de datos de manera efectiva en la interfaz de usuario.

* **_ RxJS:_**

> **_Descripción:_** Librería de JavaScript para programación reactiva. Especializada en la creación de flujos de datos asíncronos y reactivos, permitiendo el desarrollo de aplicaciones escalables y eficientes.

* **_Spring Reactor:_**

> **_Descripción:_** Framework de Java enfocado en la programación reactiva. Su objetivo es la creación de aplicaciones escalables y eficientes mediante el uso de flujos de datos reactivos.

* **_Akka:_**

> **_Descripción:_** Framework para la construcción de sistemas distribuidos y concurrentes en Scala y Java. Incluye Akka Streams, una implementación reactiva diseñada para manejar flujos de datos de manera eficiente.

***
# Operadores
Los operadores desempeñan un papel fundamental en la programación reactiva, permitiendo realizar diversas operaciones de manera declarativa y funcional sobre flujos de datos asíncronos. Estos operadores facilitan el manejo de flujos de datos de manera más sencilla y legible. Aquí algunos de los operadores más comunes:

* **_map:_**

> Función: Transforma cada elemento del flujo de entrada mediante una función dada.

* **_filter:_**

> Función: Filtra los elementos del flujo de entrada que cumplan con una condición específica.

* **_reduce:_**

> Función: Reduce el flujo de entrada a un único valor mediante una función reductora.

* **_merge:_**

> Función: Combina dos flujos de datos, fusionando sus elementos en un único flujo.

* **_ flatMap:_**

> Función: Mapea cada elemento del flujo de entrada a un nuevo flujo de datos, aplanando así una secuencia de valores.

* **_Do-on-next:_**

> Función: Ejecuta una acción específica cuando ocurre un cambio en el flujo de datos.

* **_Tap:_**

> Función: Muestra por consola cada elemento del flujo de datos, facilitando la depuración y seguimiento del flujo.

* **_Delay:_**

> Función: Introduce un retraso en el flujo de datos, permitiendo gestionar la temporización de los eventos.

* **_Distinct Until:_**

> Función: Emite cada valor único del flujo de entrada hasta que ocurre un cambio, evitando la repetición de valores consecutivos.

* **_Sample:_**

> Función: Muestra un porcentaje aleatorio de los elementos del flujo de entrada, ofreciendo un muestreo representativo del flujo de datos.

Estos operadores proporcionan herramientas poderosas para manipular flujos de datos de manera eficiente, aplicando transformaciones, filtrados y combinaciones de manera declarativa y funcional.