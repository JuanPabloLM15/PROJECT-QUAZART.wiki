# **¡BIENVENIDOS A PROYECT QUAZART!**

<p align="justify">Este es un proyecto independiente desarrollado principalmente para el aprendizaje de la ciencia por medio de un juego, su objetivo principal es motivar a las personas fuera del nicho de la ciencia a interesarse y documentarse un poco acerca de los temas tratados.</p>

## **ACERCA DEL JUEGO**

<p align="justify">El juego intenta imitar el estilo RPG en cual se introduce a una época postapocalíptica en al cual el humano esta a punto de destruir su planeta, el personaje tiene que recopilar los conocimientos relevantes del mundo antiguo, tendrá que buscar y resolver acertijos mientras se le comentan datos referentes a cada una de las épocas, a este proyecto se le conoce como PROJECT QUAZART, ¿Serás capaz de crear la enciclopedia?</p>

![](https://i.imgur.com/RJK8TzS.png)
![](https://i.imgur.com/A6XPfYk.png)

![](https://i.imgur.com/vJMQoKJ.png)
![](https://i.imgur.com/HfnWBgT.png)


## **INFORMACION PROGRAMACION**

<p align="justify">En el directorio encontraras dos carpetas, una es el instalable del videojuego por si simplemente lo quieres probar y la segunda corresponde al código del juego, siéntete libre de usar o modificar cualquier código que necesites, el juego esta básicamente escrito usando la librería pygame, dentro de la carpeta ‘GAME CODE’ estarán los subniveles del juego, cada uno de estos corresponde a una época temporal, los enlistare en orden cronológico por si quieres modificar cualquiera de estos archivos **(SPOILERS)**.</p>

Los archivos que corresponden a cada época son: 

* 	**INTRO:** ['Cinematic.py']

*	**BACK TO GREECE:** ['avance 8.py', 'NPC- HOUSE.py', 'INSIDE PAPER.py', 'NPC- HOUSE 2.py', 'RPGS.py' 'BOSS BATTLE.py'].

*	**LONDON:** ['OLDTOWN.py', 'INSIDE NEWTON.py', 'BOSS BATTLE 1.py']

*	**CURIE:** ['RPGSTILE.py', 'BOOS BATTLE 2.py']

*	**EINSTEIN:** [TOWN.py', DARK.py', 'BOSS BATTLE 3.py']

*	**TESLA:** [FOREST.py', 'BOSS BATTLE 4.py']

*	**OUTRO:** ['Cinematic final.py']

<p align="justify">Otras carpetas que pueden ser de utilidad son la correspondientes a las imágenes, están contenidas en las carpetas ‘img’ y ‘cinematics’, dentro de la primera se encuentran todas las imágenes que se necesitan para correr los ciclos for dentro del código y generar el efecto de gif, en cada carpeta encontraras imágenes enumeradas desde 0 hasta la el numero de archivos en la carpeta, en otro caso puede encontrar archivos nombrados como ‘c (#)’ donde # corresponde al número de la imagen, en este caso en lugar de comenzar en 0 comienza en 1, esto fue hecho por comodidad al momento de generar el ciclo, al ser demasiadas imágenes enumerar a mano era muy tedioso por lo que se opto por nombrarlas con el prefijo c y que Windows las enumerase, en caso de que se quiera modificar esa segunda carpeta, en el ciclo for dentro del código del juego, se llamara la carpeta con ese prefijo, por lo que si se quiere modificar y usar el formato del primer caso, se tendrá que modificar de igual modo el ciclo for.</p>

![](https://i.imgur.com/G3HxVfG.png)

![](https://i.imgur.com/Vbdvxji.png)
 
## **CARGA DE NIVELES**

<p align="justify">Los niveles fueron exportados con la librería pickle, por lo cual si se quieren modificar se tendrá que hacer directamente en los Level Editor, los cuales están en un la carpeta ‘Level Editor’, cada uno de estos corresponde con los editores de los niveles de cada etapa, este editor lee los niveles dependiendo del nivel en donde estén, este corresponde con un número, por lo cual si se quiere leer y modificar los niveles hechos específicos para el juego, se debe modificar el código de lectura del Editor al cual corresponde el nivel de la carpeta ‘leveldata’, habrá casos para los cuales se siga manejando el formato de números por ejemplo 'Avance 8.py' el cual corresponde al ‘level9_data.csv’ por lo cual se debe revisar el código fuente de cada uno de los archivos antes de intentar modificar estos valores.</p>

**TILES DE CADA NIVEL**

<p align="justify">Dentro de la carpeta tiles se encuentran las imágenes que corresponden a los sprites de los bloques, decoraciones y objetos usados en cada nivel el que especifica la carpeta que corresponde, estas carpetas son leídas en el Level Editor, por lo cual se tendrá que modificar en caso de querer hacer uso del anteriormente mencionado.
Estos son leídos de forma que cada número corresponde a un tile por lo cual, en la carga de nivel, el archivo de data, cargara la imagen a la cual corresponde el número, por lo que si se quiere agregar o modificar el nivel se tiene que tener en cuenta el numero al que corresponde y su imagen, puede que el Level Editor no funcione si se tiene especificada una ruta de tiles que tiene muchas más imágenes o menos a las que el archivo data hacer referencia.</p>

![](https://i.imgur.com/IdxuZ1r.png)
 
## **FUENTES Y MUSICA**

<p align="justify">Estas están en las carpetas ‘font’ y ‘music’ correspondientemente, dentro de la primera se encuentran las fuentes usadas, son de libre uso, la segunda corresponde a la música usada en cada nivel y sonidos del personaje además de estar los audios usados por el radio dentro del juego, la mayoría de los audios están en formato mp3 y dentro del nombre se especifica a que nivel corresponde, en caso de los bosses se coloca un sufijo dependiendo el nombre del jefe, ejemplo: Einstein corresponde BOSSE.mp3.</p>

## **CLASES Y DEFINICIONES PRINCIPALES DEL CODIGO**

•	**Class player():**

def __init__(self, char_type ,  x,  y,  scale,  speed):


<p align="justify">La clase jugador recibe como parameros en orden: char_type el cual  es el nombre de la subcarpeta dentro ‘img’, en la que están las animaciones del jugador. Dentro de estas subcarpetas deben estar las animaciones correspondientes a la lista animations_types, la cual esta definida posteriormente dentro de la clase, por ejemplo:</p>

![](https://i.imgur.com/Ci4q6av.png)
 
<p align="justify">Posteriormente se crea una lista vacía a la cual se agregarán las imágenes de la animación correspondiente, por default inicia en 0, esto se hace como un ciclo for como se muestra a continuación:</p>

![](https://i.imgur.com/hZdg1P8.png)
 
<p align="justify">Los parámetros x, y, scale corresponde a la ubicación en pixeles en donde se dibujará nuestro personaje y la escala a la que se redimensionará nuestras imágenes.</p>

Por último, el parámetro speed nos dará la velocidad del personaje y cuantos pixeles se actualizará el personaje.

![](https://i.imgur.com/fw4RqTb.png)
 
Siendo dx la nueva posición que tendrá nuestro personaje después de apretar la tecla de movimiento.

•	**Cinematic():**

def __init__(self, root, format):

<p align="justify">La clase Cinematic recibe como parámetros, la ubicación de las imágenes a las cuales se quiere dar la ilusión de gif, la mayoría de estas imágenes son gifs divididas en imágenes cada ciertos frames, por lo que en algunos casos pueden haber mas de 100 en una sola carpeta, y el formato en el que están estas imágenes.
La parte fundamental de esta clase de encuentra en su .draw el cual se muestra acá por que corresponde a la ilusión de movimiento dentro de todo el juego, se usa principalmente esta forma para animar cada personaje, imagen o fondo del juego.</p>

![](https://i.imgur.com/tgIiH9f.png)
 
<p align="justify">Lo que se hace es contar la cantidad de imágenes que hay en la carpeta especificada y hacer un ciclo for desde donde corresponda como se especifica en imágenes y cinematic que se mencionó unos párrafos atrás, se carga la imagen y se transforma al tamaño requerido para este caso toda la pantalla y se dibuja de nuevo para este caso en especifico en la esquina superior izquierda, posteriormente se crea un pequeño delay con la librería time para que no se actualice demasiado rápido la animación especifica.</p>



