* Tipo: Plataformas 2d (o 2.5d)
* Referencias: [Super Mario Bros.](https://www.youtube.com/watch?v=ia8bhFoqkVE&t=4s), [Super Meat Boy](https://www.youtube.com/watch?v=snaionoxjos&t=16s), [Runner](https://www.youtube.com/watch?v=RKFJHH9iklQ)

### Idea:
El jugador controla un loco en un manicomio con el objetivo de escapar. Por el escenario hay repartidas varias pastillas para controlar la locura. El nivel de locura aumenta con el tiempo haciendo que el jugador pase por diferentes fases, durante las cuales el juego se altera. Al principio el jugador juega de forma "normal" sin casi enemigos y a medida que avanza en las fases, la velocidad del personaje aumenta y algunos personajes u objetos del mapa se vuelven peligrosos o más peligrosos. 

Posibles fases(velocidad):

* Fase 1: Calma (x1)
* Fase 2: Nervios (x1.5)
* Fase 3: Locura (x2)
* Fase 4: Demencia Total (x3)

Posibles enemigos(fase1/fase2/fase3/fase4):

* **Doctor** (inofensivo/daño por contacto/canibal/asesino armado)
* **Fichero** (inofensivo/te mira/muerde/salta y muerde)
* **Plantas** (inofensivo/aspecto maligno/muerde/dispara)
* **Pajarito** (inofensivo/cuervo/buitre/dragon)
* **Gato** (inofensivo/huye/huye/tigre)
* **Camilla** (inofensivo/inofensivo/cama elástica/cama elástica)

**Es interesante que algunos objetos tengan menos de 4 estados o que sean beneficios con más nivel de locura**

Lo interesante del juego sería ofrecer un speedrun en el que el jugador decide cuánto arriesgar (comiendo o no pastillas) para aumentar su velocidad y peligros del mapa. Si quiere superarse tendrá que arriesgar cada vez más. 

**El juego va de CORRER**

![](http://www.hotelroomsearch.net/im/hotels/fr/la-pyramide-6.jpg)

### Principales mecánicas:
* **Antorchas:** El jugador recoge antorchas de las paredes para iluminar su camino, una vez cogida se empiezan a consumir en el tiempo, con las antorchas se pueden realizar varias acciones, una de ellas usarla a forma de bengala para distraer a la momia.
* **Sarcófagos:** El jugador puede investigar sarcófagos y usarlos de varias maneras, una de ellas ocultarse dentro.

![](https://images-na.ssl-images-amazon.com/images/I/51tyV49lC0L.jpg)

* **Momia:** Ente que patrulla y persigue al jugador. Si te atrapa te mata (ref: [Alien Isolation deaths](https://www.youtube.com/watch?v=6XIhMBAYfBU))

![](http://www.ancient-origins.net/sites/default/files/field/image/mummy-wrapped-in-linen.jpg)

* **Investigar:** Cerca de una pared u objeto, el jugador mantiene un botón (y podrá desplazarse lentamente en el caso de la pared) para investigar, el mando vibrará si hay algo que hacer. Sirve para descubrir trampas o pasadizos secretos. La cosa es gestionar el tiempo de luz que te dan las antorchas con el tiempo que usas para investigar (la acción de investigar podría consumir parte de la antorcha)

* **Puzles/Trampas:** En el mapa hay trampas que el jugador deberá sortear para seguir avanzando. Algunas de estas trampas podrían activarse por cruzar corriendo por cierto suelo, por cruzar de pie por cierto suelo, por tocar rayos de luz... Está por concretar. ref: [UE4 trap samples](https://www.youtube.com/watch?v=l79bcdWBZ1s)

* **Gran puerta:** Fácilmente distinguibles, estas puertas se cierran nada más cruzar el jugador, sirven para indicar que se enfrenta a una zona nueva o para librarse de la momia (temporalmente). Su función es dar al jugador un momento de seguridad. 


***


### Pros:
* Proyecto muy contenido a nivel funcional (Paredes, puerta, momia, antorchas, sarcofagos y trampas, nada más)
* Jugador en **1a persona**, no hay que hacer el personaje (como mucho sus manos)
* **Mapa modular**, se necesitaría una cantidad muy pequeña de assets modulares que se podrían repetir fácilmente dado que es una pirámide y que está a oscuras
* **Calidad hiper realista** de modelos y mapas (4k + Substance), ya que solo hay un personaje (momia) y se repiten con frecuencia los assets
* Posibilidad de usar **Unreal Engine 4**, ningún grupo lo usa y buena base de 1a persona para empezar
* Algún artista de otro grupo interesado en hacer la momia, dado el protagonismo que tiene en el proyecto

### Cons:
* **Escultura digital**
* **Animaciones de manos** en 1a persona (Aunque no es necesario para hacerlo funcionar)
* **Animaciones de momia** importantes (Aunque se podrían evitar las animaciones de muerte con un fundido a negro. ref: [Slenderman (end of video)](https://www.youtube.com/watch?v=-aOIarxh3Y4))
* **Diseño complejo** (todo un reto hacer el gameplay y el mapa interesantes)
* **Sonido**, juega un papel clave (Aunque tenemos a un músico buenísimo y motivado)