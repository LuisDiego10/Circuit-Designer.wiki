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
Para el proyecto, se utiliza un grafo dirigido para modelar un circuito electrónico compuesto de fuentes y resistencias. De esta forma se obtiene una conexión entre todos los componentes que conforman el circuito a través de los nodos y los arcos. 

Para esto el paquete grafo contiene la clase _**Node**_, donde se encuentra todos los atributos  (nombre, valor, arcos, posición, rotación y tipo) que debe contener los nodos del grafo, que en este caso corresponden a nodos de batería y de resistencia.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassNode.PNG)

Además de los distintos métodos para definir el nombre, el valor, las distintas operaciones de inserción y borrado de arcos y nodos.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassNode2.PNG)

Además en el proyecto se encuentra la clase principal del grafo donde se encuentran todos los atributos y métodos necesarios para mantener actualizado el modelo eléctrico completo con sus inserciones, eliminaciones y sus algoritmos de ordenamiento y otros. 

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassGraph.PNG)

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/ClassGraph2.PNG)

## e. Descripción detallada de los algoritmos desarrollados.

### e1. Algoritmos de ordenamiento
Los algoritmos de ordenamiento, nos permiten ordenar la información de distinta forma. Existen distintas formas para realizar esta tarea, y cada una presenta distintas características, ventajas y desventajas. En Circuit Designer se utilizan dos de estos para ordenar de forma ascendente y descendente el nombre de las resistencias.  

#### Quicksort
Es un algoritmo de ordenamiento rápido utilizado en Circuit Designer como ordenamiento descendente
##### Descripción
* Elegir un elemento del conjunto de elementos a ordenar, al que llamaremos pivote.
* Resituar los demás elementos de la lista a cada lado del pivote, de manera que a un lado queden todos los menores que él, y al otro los mayores. Los elementos iguales al pivote pueden ser colocados tanto a su derecha como a su izquierda, dependiendo de la implementación deseada. En este momento, el pivote ocupa exactamente el lugar que le corresponderá en la lista ordenada.
* La lista queda separada en dos sublistas, una formada por los elementos a la izquierda del pivote, y otra por los elementos a su derecha.
* Repetir este proceso de forma recursiva para cada sublista mientras éstas contengan más de un elemento. Una vez terminado este proceso todos los elementos estarán ordenados.
Como se puede suponer, la eficiencia del algoritmo depende de la posición en la que termine el pivote elegido.

* En el mejor caso, el pivote termina en el centro de la lista, dividiéndola en dos sublistas de igual tamaño. En este caso, el orden de complejidad del algoritmo es \Omega(n·log n).
* En el peor caso, el pivote termina en un extremo de la lista. El orden de complejidad del algoritmo es entonces de O(n²). El peor caso dependerá de la implementación del algoritmo, aunque habitualmente ocurre en listas que se encuentran ordenadas, o casi ordenadas. Pero principalmente depende del pivote, si por ejemplo el algoritmo implementado toma como pivote siempre el primer elemento del array, y el array que le pasamos está ordenado, siempre va a generar a su izquierda un array vacío, lo que es ineficiente.
* En el caso promedio, el orden es O(n·log n).

No es extraño, pues, que la mayoría de optimizaciones que se aplican al algoritmo se centren en la elección del pivote.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Quicksort.PNG)

#### Mergesort
Es un algoritmo de ordenamiento externo estable basado en la técnica divide y vencerás. Es de complejidad O(n log n) utilizado en Circuit Designer como ordenamiento ascendente

##### Descripción  
Conceptualmente, el ordenamiento por mezcla funciona de la siguiente manera:

* Si la longitud de la lista es 0 o 1, entonces ya está ordenada. En otro caso:
* Dividir la lista desordenada en dos sublistas de aproximadamente la mitad del tamaño.
* Ordenar cada sublista recursivamente aplicando el ordenamiento por mezcla.
* Mezclar las dos sublistas en una sola lista ordenada.
El ordenamiento por mezcla incorpora dos ideas principales para mejorar su tiempo de ejecución:

* Una lista pequeña necesitará menos pasos para ordenarse que una lista grande.
* Se necesitan menos pasos para construir una lista ordenada a partir de dos listas también ordenadas, que a partir de dos listas desordenadas. Por ejemplo, sólo será necesario entrelazar cada lista una vez que están ordenadas

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Mergesort.PNG)

### e2. Dijkstra 
El algoritmo Dijkstra es un algoritmo utilizado para determinar el camino más corto en un grafo, desde un vértice, hasta los demás vértices.  En Circuit Designer Dijkstra es utilizado para mostrar el camino de menor tensión.

##### Descripción:
La idea subyacente en este algoritmo consiste en ir explorando todos los caminos más cortos que parten del vértice origen y que llevan a todos los demás vértices; cuando se obtiene el camino más corto desde el vértice origen hasta el resto de los vértices que componen el grafo, el algoritmo se detiene. Se trata de una especialización de la búsqueda de costo uniforme y, como tal, no funciona en grafos con aristas de coste negativo (al elegir siempre el nodo con distancia menor, pueden quedar excluidos de la búsqueda nodos que en próximas iteraciones bajarían el costo general del camino al pasar por una arista con costo negativo).
 
![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Dijkstra.PNG)

### e3. Exportar e Importar el grafo
Para la Exportacion e Importacion del grafo se hace uso de una combinatoria de Json junto con especificaciones determinadas por el grupo.

#### Json
Json es un estandar para la representacion de clases. Este se basa en describir como texto por medio de una serie de reglas. Esto permite que cualquier objeto pueda ser transformado a Json rapidamente y viceversa ya que independientemente del lenguaje se usaran siempre las mismas reglas.

En Circuit Designer Json es usado para guardar el estado de actual de los nodos y cargarlos de nuevo al sistema.

#### Adaptaciones y archivo
El estandar Json se usa para guardar la informacion de cada nodo y de la matriz de adyacencia del grafo. Esto se escribe en un archivo en el que se decidio usar el sufijo .graph. Dentro de este archivo se guardan solo los datos necesarios para reconstruir el grafo, esto se hace creando una copia de cada nodo con la informacion necesaria y guardando el json de ese objeto. Dentro del archivo .graph a los nodos se les agregar una demarcacion que corresponde a un "@" al inicio de la linea.

Esta demarcacion es utilizada al momento de cargar el .graph para evitar que una modificacion erronea del archivo resulte en un error. La carga del .graph en el programa se realiza por medio de json y utilizando la matriz de adyacencia para recrear las conexiones entre nodos.

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Export.PNG)

### e4. Interfaz gráfica
La interfaz gráfica fue realizada mediante dos módulos de python para este fin como lo son Tkinter y Pygame.

#### Pygame
Pygame es un conjunto de módulos de Python, que permite la creación de videojuegos en dos dimensiones de una manera sencilla. Orientado al manejo de sprites, y se puede prototipar y desarrollar rápidamente. También se puede utilizar para crear programas multimedia o interfaces gráficas de usuario.

En Circuit Designer este es utilizado para realizar la representación del grafo de la siguiente forma:

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Pygame.PNG)

#### Tkinter
Es una librería que proporciona a las aplicaciones  de Python una interfaz de usuario fácil de programar. Además es un conjunto de herramientas GUI de Tcl/Tk (Tcl: Tool Command Language), proporcionando una amplia gama de usos, incluyendo aplicaciones web, de escritorio, redes, administración, pruebas y muchos más.

En Circuit Designer es utilizado para realizar el menú de modificaciones de baterías y resistencias. Como se muestra a continuación:

![](https://github.com/LuisDiego10/Circuit-Designer/blob/main/Wiki/Tk.PNG)

## f. Implementaciones externas

### GitHub
Github es un sistema de gestión de proyectos y control de versiones de código, una plataforma de red social diseñada para desarrolladores. Permite la contribución de un proyecto entre diferentes personas al mismo tiempo al poder modificar, quitar, agregar líneas de código simultáneamente. Se utiliza en este proyecto para planificar y realizar un seguimiento del trabajo, además que permite el trabajo en conjunto de una manera realmente sencilla y cómoda.

### Lucidchard
Lucidchart es una herramienta de diagramación que permite colaborar en tiempo real, además de crear diagramas de flujo, organigramas, esquemas de sitios web, diseños UML, mapas mentales, entre otras muchas otras funciones de una manera fácil de comprender y de crear. En esta ocasión, se utilizó para crear los diagramas de clases basados en UML y para la creación del diagrama de arquitectura.

***

## g. Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.
Gracias a este proyecto se superaron diversos retos y obstáculos que se interpusieron en el camino, como la disposición de tiempo en un lapso muy reducido, por lo cual se trabajó durante parte de las semanas no lectivas. Asimismo, gracias a la implementación de Tkinter dentro del proyecto, se logra una mejor implementación de múltiples ventanas las cuales facilitan una mejor dinámica para la asignación de valores de los componentes. 

La adición de explorar y aprender acerca de los componentes eléctricos le puso un extra de dificultad, sin embargo fue muy beneficioso para aprender temas relacionados con futuros cursos a llevar. Estos temas nos ayudan a enriquecer nuestro conocimiento para llevarlos consigo a cursos relacionados con electrónica y comprender un poco mejor sobre su funcionamiento.

Este proyecto es muy interesante, tanto por la parte programada con su parte electrónica, se aprende por las dos partes información valiosa para futuros cursos, y porque no, para la vida. La organización y disposición de los integrantes, incluso en su tiempo libre, fue fundamental para la creación y planificación del trabajo. Esto refleja una gran cualidad por parte de los 3, ya que se sacrificó su tiempo libre para planear y ejecutar de la manera más efectiva la ejecución y finalización del programa.

***