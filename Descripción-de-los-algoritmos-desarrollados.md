## **Uso de múltiples variables globales**
Para la mayoría de acciones que afectan la partida: Control del challenge actual, obtención y detección de poderes, transiciones de challenges, aumentos a la puntuación total de los jugadores, fin de la partida, reproducción de música de fondo, control de todos los hilos.
La mayoría se basan ya sea en contadores, donde dependiendo de el numero de estos, ocurre una acción o bien, de variables definidas como una lista de un elemento único, el cual tiene un valor booleano, donde al cambiar el valor de este se activa un hilo o proceso.

## **Funciones de conectividad para la comunicación con el Servidor**
La obtención del orden en el que se jugaran los challenges de parte del Servidor, el envió de la información del token tomado por un jugador (construcción de árboles) y en general toda la emisión y recepción de mensajes mediante sockets entre en cliente y el servidor.
Con una lectura basada en dividir el mensaje utilizando los respectivos métodos Split, donde cada posición tiene un valor, por ejemplo: AVL,1,72 (Árbol, jugador, valor del nodo)

## **Creación de hilos para simular diferentes animaciones**
Se crearon hilos para representar la caída de un jugador por un precipicio, el recibimiento de un ataque y la utilización del poder AirJJump. Todos se manejan de manera similar, recibiendo como parámetros la posición actual del jugador al ser activados por alguna acción. Cada uno crea una imagen auxiliar para simular el movimiento correspondiente, mientras que la posición real de jugador se traslada a la posición final de la imagen auxiliar al terminar la animación.

## **Movimiento con cambio de sprites**
El movimiento izquierda/derecha de los jugadores esta basado en una transición de imágenes que se realiza al pulsar las teclas. El contador de cada jugador será el encargado de controlar esta transición, de manera que, al moverse hacia atrás, el contador disminuye y al moverse hacia adelante, el contador aumenta. De esta forma, el Sprite se actualiza con cada movimiento, simulando una animación, pero no como la de los hilos.

## **Sistema de ataque (Force Push).**
Un jugador podrá atacar siempre y cuando el contador de poder indique que este ha obtenido el ForcePush. Si el jugador pulsa la tecla de atacar y se encuentra realmente cerca del oponente, este ultimo es desplazada hacia la dirección en donde se realizó el ataque, mediante el hilo Retroceder. Si el atacado tiene activado el escudo, este no es desplazado, pero pierde la protección.

## **Sistema de defensa (Shield)**
Si el contador de poder indica que el jugador ha obtenido el poder Shield (3), una imagen es cargada alrededor del mismo y lo estará hasta que lo pierda o tome otro poder. Este poder lo defiende de un ataque con el ForcePush.

## **Movimiento entre plataformas**
El sistema de subida en plataformas funciona mediante rangos de coordenadas, si el método de saltar del jugador pone sus coordenadas dentro de uno de estos rangos, este se mueve inmediatamente a la plataforma superior, según corresponda. Por otro lado, es posible bajar a una plataforma inferior si las coordenadas X del jugador superan las de su plataforma actual o bien, si el jugador pulsa su tecla de movimiento hacia abajo, siempre y cuando haya una plataforma justo debajo y esta no este a una distancia superior a una plataforma.

## **Estrellas y tokens**
Estos dos hilos son activados por su variable global correspondiente (cambio en su valor booleano). La estrella siempre es la misma imagen, y su hilo se reinicia cuando es colisionada por un jugador o sobrepasa la altura de la pantalla; si esta es colisionada, se crea una instancia de la clase Power, la cual indicará el poder que el jugador ha obtenido, alterando en el proceso el valor del contador de poder del jugador. Por otra parte, los tokens se manejan bajo un mismo hilo, pero como su imagen no será siempre constante, cada vez que un token sea colisionado o de igual forma se pase de la pantalla, se realiza una nueva instancia de la clase Token, de manera que se carga una nueva figura con un nuevo valor, esto aleatoriamente.

## **Puntuación**
La puntuación es manejada de dos maneras, parcial y total, y ambos son atributos del jugador. La puntuación parcial corresponde a la puntuación que el jugador lleva durante el challenge actual, por lo que, cuando un challenge termina, se activa la variable global correspondiente que indica que se debe sumar este valor a la puntuación total o acumulada. Esto fue implementado así pues si el jugador toma un nodo incorrecto, su puntuación y árbol actual deben reiniciarse. Es importante mencionar que la puntuación total es la que define al ganador.

## **Fin de la partida**
El juego se acaba cuando la transición de challenges haya terminado, en otras palabras, cuando el tiempo haya activado a la variable global que indica que el ultimo challenge de la lista obtenida por el servidor ha concluido. Es entonces cuando se genera una imagen en pantalla, mostrando al ganador.

## **Clase Vital (Player)**
Mediante la clase jugador es posible controlar absolutamente todas las colisiones del mismo (estrellas y tokens), así como todo lo que tenga que ver con movimiento, cambio de imágenes (sprites) y en general, la base de toda la jugabilidad por el usuario. Todo esto es posible mediante sets, gets y diferentes métodos de acciones como, por ejemplo, ActualizarSprite, Salto, etc…  