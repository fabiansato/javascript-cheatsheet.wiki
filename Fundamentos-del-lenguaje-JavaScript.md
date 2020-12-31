1. ## **Fundamentos del lenguaje JavaScript**


JavaScript surge como lenguaje “del lado del cliente”, es decir, que se ejecuta en el navegador del usuario. Tiempo después, JavaScript fue envuelto en una capa C++ y de esta forma se hizo posible su uso “del lado del servidor” mediante NodeJs.
Cada navegador trae dentro de sí, la capacidad de interpretar y ejecutar el código JavaScript. Desde JavaScript es posible modificar la visualización y comportamiento de la página web que lo incluye mediante el DOM que es la interpretación de la página por parte del navegador.
En el presente documento trataremos la sintaxis del lenguaje JavaScript. El lenguaje JavaScript mantiene una sintaxis similar a lenguajes como C, PHP, JAVA, C#. Si bien la sintaxis es similar, tiene algunas particularidades que iremos viendo en el documento.

2. ## **Introducción a los conceptos básicos de JavaScript**
JavaScript es un lenguaje de programación orientado a objetos, donde no hay distinción entre los tipos de objetos. Es un lenguaje con tipado dinámico donde la responsabilidad de la asignación del tipo no es del desarrollador sino que el lenguaje la elige de forma automática en función del valor que tome la variable. Posee una biblioteca de objetos estándar como Array, Date y Math y también un conjunto central de elementos del lenguaje tales como operadores, estructuras de control, etc.

Arrancar con JavaScript es muy fácil, solo necesitas un navegador y un editor de texto enriquecido como Visual Studio Code, Atom, Sublime, etc.

Del navegador vamos a utilizar también la consola que muestra información sobre la página web que se está ejecutando en ese momento.


Gramática y tipos
JS es case-sensitive (distingue entre mayúsculas y minúsculas). Por ejemplo: 

`var Edad = 18;`

`var edad = 21;`

Edad no es la misma variable que edad.

El final de cada sentencia lleva un ; (punto y coma)


## Comentarios
Hay 2 tipos de comentarios: de una sola línea y de varias líneas. Ejemplo comentario de una sola línea:

