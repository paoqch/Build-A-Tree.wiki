Para el proyecto Build-A-Tree se implementaron estructuras de datos lineales como Arrays y las más importantes las jerárquicas que son la base del modo de juego.

## ** Arrays**
Esta estructura es de gran importancia ya con esta, se da la comunicación entre el cliente y el servidor, sus mensajes son un array para que sea más fácil utilizar el mensaje en el otro lenguaje. Cuando colisiona un jugador con un token en el cliente, este envía un mensaje al servidor en forma de array, el cual contiene el árbol del reto que se esta jugando, el jugador que lo tomo y el valor de ese nodo para que el árbol nos retorne el árbol construido.

Luego se desarrollaron las estructuras jerárquicas:

## ** BinarySearchTree**
Para esta estructura es necesario implementar un Nodo que maneja las variables del árbol, seguidamente se realiza una clase donde se comienza a implementar las operaciones que puede realizar esta estructura de datos. Esta es la estructura jerárquica más sencilla, por lo que la única operación que se le programó fue la inserción de elementos al árbol. También se programa una función para que nos imprima el árbol y otra la poderlo recorrer en formato In Orden.

## ** AVLTree**
Este árbol es muy parecido al anterior, lo que diferencia uno de otro es que esta estructura requiere un balanceo en el árbol, por lo que se le programa un método que se realice esto, para que la estructura se balance se deben crear otros métodos que realicen las rotaciones correspondientes cuando se inserta un nodo al árbol con la operación de insertar. Al igual de la estructura anterior se programa una función de imprimir el árbol y de recorrerlo de forma In Orden.

## **SplayTree**
Esta estructura es un poco compleja ya que cada nodo ingresado debe volver a la posición de la raíz, para que esto se cumpla en la operación programada de insertar, se programa tres diferentes métodos para que realice esta función los cuales son: splay, rotación derecha y rotación izquierda, de esta forma se cumple esa característica de esta estructura. De igual forma se programa una función de imprimir el árbol y de recorrerlo de forma In Orden.

## ** BTree**
Esta es la estructura  más complicada implementada en este proyecto ya que este árbol se basa en nodos y hojas, donde sus hojas deben estar al mismo nivel. A esta estructura de igual forma se le implementa la operación de insertar para poder insertar los valores obtenidos por los jugadores, se implementa un metodo para recorrer de forma In Orden y otras operaciones que no son tan necesarias en este juego, pero que se pueden llegar a utilizar.