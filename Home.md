Welcome to the twQ103-juego-de-laberintos wiki!

JUEGO DE LABERINTOS
GRUPO Q103
JAVIER GARCÉS BRAVO
AITOR SÁNCHEZ SAN MARTÍN
ADRIÁN LÓPEZ BOLAÑOS

OBJETIVO DEL TRABAJO

El trabajo que se ha planteado realizar es un juego de laberintos en el cual el usuario pueda elegir entre diversos niveles de dificultad , niveles del 1 al 5, siendo el 1 nivel de dificultad más fácil y el nivel 5 el nivel de dificultad más dificil. El usuario tendrá la posibilidad de realizar el laberinto cuantas veces quiera y comparar resultados en una tabla de valores con sus mejores puntuaciones. 

Para el movimiento del jugador por el laberinto se usará el sistema asdw que irá moviendo un asterisco a lo largo del laberinto y el objetivo final se pondrá con un ‘@’ impreso en pantalla.

FUNCIONALIDADES

El usuario puede seleccionar varios niveles en función de la dificultad del laberinto.

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/men%C3%BA.PNG

En éste enlace puede ver un ejemplo del laberinto nivel 1:

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/LaberintoNivel1.PNG

En éste enlace puede ver un ejemplo del laberinto nivel 5:

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/LaberintoNivel5.PNG

El usuario podrá guardar la información de un laberinto, para continuar o retomar dicha partida posteriormente. El usuario también podrá cargar el último laberinto guardado y continuar con él.

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/CargarLaberinto.PNG

Al usuario se le facilitarán las estadísticas de los laberintos, informándole de cuantas veces se ha jugado en un nivel de laberinto y el número medio de movimientos que se han realizado para completarlo con éxito.

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/EstadisticasLaberintos.PNG

Por último, el usuario podrá salir del programa en el momento que él elija.




GUÍA DE UTILIZACIÓN

En primer lugar aparece el menú principal en el cuál el usuario podrá elegir entre diferentes opciones.

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/men%C3%BA.PNG

Una vez seleccionado un laberinto, el usuario tratará de llevar el asterisco al @ del final en el mínimo de movimientos posibles.

Instrucciones para mover el asterisco:
W – Moverse hacia arriba
S – Moverse hacia abajo
A – Moverse hacia la izquierda
D – Moverse hacia la derecha


EXPLICACIÓN SOBRE FUNCIONES IMPLEMENTADAS

En el void main (función principal) declara todas las funciones que utilizaremos y abre el fichero laberintos.txt. de formato lectura . Una vez abierto procede a leer los cinco laberintos que los  guarda en una matriz llamada laberinto. En la matriz laberinto , la primera coordenada se refiere al número de laberinto , y la 2 y 3 hacen referencia a la dimensión de cada laberinto.

El laberinto en el fichero esta formado por almohadillas(#) simulando las paredes y por ‘Z’ simulando espacios. Una vez cargado en memoria las ‘Z’ se sustituyen por espacios.

la función `int juego (int numero, int xmax, int ymax, int movimientos,char laberinto[6][40][60])`  tiene distintos fragmentos.

https://github.com/aigora/twQ103-juego-de-laberintos/blob/master/Images/intjuego.PNG





