# Welcome to the Circuit-Designer wiki!

***

## a. Breve descripción del problema
Este proyecto está enfocado a crear un simulador de corriente continua de circuitos electrónicos resistivos, el cual es todo aquel circuito cuyos elementos pueden ser resistencias o fuentes de poder. Una resistencia es un componente electrónico que se opone al paso de la corriente y cuyo comportamiento podría ser modelado por la famosa Ley de Ohm.

El simulador debe ser implementado en Python y debe ser capaz de simular circuitos electrónicos resistivos con configuraciones en serie, paralelo o una combinación de ambas configuraciones. Además, debe tener 3 modos: Sistema en modo diseño, Sistema en modo simulación y Sistema en modo importación y exportación. 

En el sistema modo diseño el usuario de elegir entre dos elementos para crear el circuito, resistencias y fuentes de poder. Además, el usuario puede especificar el valor del componente y su nombre. Si selecciona una fuente, se tiene que poder especificar el valor de tensión de esa fuente, medido en volts. Es necesario permitirle rotar cada elemento del circuito y elegir manualmente los nodos donde se conecta cada terminal de un elemento específico.

En el sistema en modo simulación el usuario puede pasar el mouse por encima de un nodo de su diseño para enfatizar el voltaje y la corriente que atraviesa dicho nodo. Además se debe mostrar el camino de mayor tensión y el de menor tensión; también se debe mostrar en la interfaz gráfica el nombre de las resistencias de manera ordenada con algún algoritmo de ordenamiento (a excepción de Selection Sort y Bubble Sort). Se debe hacer un ordenamiento ascendente y descendente.

En el sistema en modo importación y exportación
En este modo el circuito debe ser representado en tiempo de ejecución como un grafo y se le debe dar la posibilidad al usuario de exportar el grafo a un archivo de texto. Este archivo debe de poderse importar al programa posteriormente y el programa debe de ser capaz de generar el mismo circuito que el exportado.
***
## b. Diagrama de clases

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Circuit%20Designer.png)

## c. Diagrama de arquitectura en formato JPEG o PNG.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Diagrama%20de%20arquitectura.png)

***

## d. Descripción de las estructuras de datos desarrolladas.

### d.1 Grafos
#### Definición
Los grafos es una estructura de datos que son utilizados para estudiar las relaciones entre diferentes tipos de información, estos tienen distintas aplicaciones en muchas áreas de nuestra vida, por ejemplo en sociología, geografía, psicología, ingenierías y por supuesto en programación. 

#### Composición
En cuanto a su composición un grafo en su totalidad es un par ordenado compuesto por vértices (v) y aristas (e); donde en la gran mayoría de los casos los vértices son de cuantificación finita. El número de vértices que componen al grafo, son las que conocemos como orden. Existe también el concepto de grado que se corresponde al número de arcos al que pertenecen de forma externa y en cuanto a las aristas también conseguimos el concepto de bucle que no es más que una arista relacionada de diversas formas con el mismo nodo.

#### Tipos
##### * Dirigido: Consta de un conjunto de vértices y aristas donde cada arista se asocia de forma unidireccional a través de una flecha con otro.
##### * No dirigido: Constan un conjunto de vértices que están conectados a un conjunto de aristas de forma no direccional.


#### Aplicación en Circuit Designer 
Para el proyecto, se utiliza un grafo no dirigido para modelar un circuito electrónico compuesto de fuentes y resistencias. De esta forma se obtiene una conexión entre todos los componentes que conforman el circuito a través de los nodos y los arcos. 

Para esto el paquete grafo contiene la clase _**Node**_, donde se encuentra todos los atributos  (nombre, valor, arcos, posición, rotación y tipo) que debe contener los nodos del grafo, que en este caso corresponden a nodos de batería y de resistencia.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassNode.PNG)

Además de los distintos métodos para definir el nombre, el valor, las distintas operaciones de inserción y borrado de arcos y nodos.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassNode2.PNG)

Además en el proyecto se encuentra la clase principal del grafo donde se encuentran todos los atributos y métodos necesarios para mantener actualizado el modelo eléctrico completo con sus inserciones, eliminaciones y sus algoritmos de ordenamiento y otros. 

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassGraph.PNG)

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassGraph2.PNG)

## e. Descripción detallada de los algoritmos desarrollados.

### e1. Algoritmos de ordenamiento
Los algoritmos de ordenamiento, nos permiten ordenar la información de distinta forma. Existen distintas formas para 

#### Quicksort


#### Mergesort


### Dijkstra 


### Exportar e Importar el grafo


## f. Implementaciones externas

### GitHub
Github es un sistema de gestión de proyectos y control de versiones de código, una plataforma de red social diseñada para desarrolladores. Permite la contribución de un proyecto entre diferentes personas al mismo tiempo al poder modificar, quitar, agregar líneas de código simultáneamente. Se utiliza en este proyecto para planificar y realizar un seguimiento del trabajo, además que permite el trabajo en conjunto de una manera realmente sencilla y cómoda.

### Lucidchard
Lucidchart es una herramienta de diagramación que permite colaborar en tiempo real, además de crear diagramas de flujo, organigramas, esquemas de sitios web, diseños UML, mapas mentales, entre otras muchas otras funciones de una manera fácil de comprender y de crear. En esta ocasión, se utilizó para crear los diagramas de clases basados en UML y para la creación del diagrama de arquitectura.

***

## g. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.
Gracias a este proyecto se superaron diversos retos y obstáculos que se interpusieron en el camino, como la disposición de tiempo en un lapso muy reducido, por lo cual se trabajó durante parte de las semanas no lectivas. Asimismo, gracias a la implementación de Tkinter dentro del proyecto, se logra una mejor implementación de múltiples ventanas las cuales facilitan una mejor dinámica para la asignación de valores de los componentes. 

***