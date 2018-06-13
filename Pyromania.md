* Tipo: Juego de Puzles en Top View
* Gráficos: Nintendo o Pixel Art
* Posibilidad de hacerlo por turnos o en tiempo real
* Referencias: 
### Idea:
El jugador controla un pirómano con el fin de quemar objetivos (y todo lo que pueda) dejando un rastro de gasolina a su paso

Empieza cada puzzle situado en un lugar preparado de un mapa en rejilla, se le comunica el objetivo del puzzle (p.e. un coche), y con un número de movimientos (gasolina disponible), va dejando un rastro a cada paso que da

Después de gastar todos sus movimientos, se recompensa al jugador con "la caída del dominó" y ver como arde todo y saltan puntos y bonus por pantalla 

![](https://image.ibb.co/c3bMHy/map1.jpg)

### Ejemplo:

El jugador dispone de 8 movimientos para quemar el coche y todo lo que pueda, llega al coche con 5 movimientos
![](https://image.ibb.co/d0eVAJ/MapA.jpg)

El jugador camina por la maleza (que no gasta gasolina) y termina
![](https://image.ibb.co/eDMGjd/MapB.jpg)

El jugador quema:
* 1 x Car
* 1 x Tree
* 3 x Grass

### Principales mecánicas:
* **Antorchas:** El jugador recoge antorchas de las paredes para iluminar su camino, una vez cogida se empiezan a consumir en el tiempo, con las antorchas se pueden realizar varias acciones, una de ellas usarla a forma de bengala para distraer a la momia.
* **Sarcófagos:** El jugador puede registrar sarcófagos y usarlos de varias maneras, una de ellas ocultarse dentro.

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
* **Escultura digital **
* **Animaciones de manos** en 1a persona (Aunque no es necesario para hacerlo funcionar)
* **Animaciones de momia** importantes (Aunque se podrían evitar las animaciones de muerte con un fundido a negro. ref: [Slenderman (end of video)](https://www.youtube.com/watch?v=-aOIarxh3Y4))
* **Diseño complejo** (todo un reto hacer el gameplay y el mapa interesantes)
* **Sonido**, juega un papel clave (Aunque tenemos a un músico buenísimo y motivado)