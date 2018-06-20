* Tipo: Shooter Vertical de naves
* Referencias: [1942](https://www.youtube.com/watch?v=WRnn-bhv-AE), [Braid](https://www.youtube.com/watch?v=uqtSKkyJgFM), [SuperHot](https://www.youtube.com/watch?v=vrS86l_CtAY)

### Idea:
El jugador pilota una nave dentro de un agujero negro enfrentándose a cientos de enemigos. El tiempo se ve afectado por varias mecánicas, algunas controladas por el jugador y otras, no

![](https://media.fromthegrapevine.com/assets/images/2015/8/interstellar-black-hole.jpg.480x0_q71_crop-scale.jpg)

### Principales mecánicas:

Hay dos líneas de tiempo, la de la partida y la del jugador. 

* **Game Time Line:** Es la velocidad de la partida y su longitud. Se representa con una línea y se marca al jugador sobre ella. 

![](https://image.ibb.co/kaWfqJ/GTL.jpg)

* **Time Combo:** Cada vez que el jugador impacta a un enemigo tiene un periodo de tiempo para matar a otro, acumula un punto, cada X puntos se aumenta la velocidad de la partida, la potencia de fuego y los puntos conseguidos (varias fases). Ref: [Guitar Hero (Multiplier mechanic)](https://www.youtube.com/watch?v=A6iPN5YbYtg)

* **Danger:** Si el jugador recibe un impacto, entra en estado de "Danger" durante (N + 3)seg, pierde los Time Combo y la Game Time Line se reduce al 30% de la velocidad normal(x1) instantáneamente recuperándose hasta el estado normal(x1) en N segundos 

* **Life Bar:** El jugador tiene una barra de vida que limita la cantidad de veces que puede entrar en "Danger". Si se agota la "Life Bar" el jugador retrocede instantáneamente X segundos en la "Game Time Line". REF: [U.N. Squadron (min 1:52)](https://www.youtube.com/watch?v=yHZm4YD-xzA)

* **Distortion:** Si el jugador recibe un impacto durante el estado de "Danger" se guarda un CheckPoint y la Game Time Line va marcha atrás. Todo se reproduce invertido(Los enemigos se reconstruyen, las balas vuelan hacía, la puntuación se pierde,...). Cuando el jugador consigue un "Time Combo" se elimina la "Distortion" y la "Game Time Line" vuelve a correr hacia adelante

* **Regnad:** Si el jugador recibe un impacto durante la "Distortion" puede entrar en "Danger" otra vez. Esto es lo que llamaremos "Regnad". Si recibe un impacto durante esta fase retrocede instantáneamente X segundos en la "Game Time Line"

* **Time Buff:** El jugador dispone de una barra de energía para gastar en aumentar su velocidad de movimiento y cadencia de disparo durante pocos segundos. Se acumula. Como mucho podría usarla dos veces a la vez, aunque algún item podría evitar este límite. Se usaría para esquivar rápidamente y/o aumentar el daño inflingido
 
* **Time Debuff:** Algunos poderes enemigos (o minas) pueden mermar la velocidad de acción del jugador, reduciendo su velocidad y cadencia de disparo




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

###

### Content:

*Must:*
* Sarcophage
* Mummy
* Door
* Altar

*Ideal:*
* Search
* Throwing torches
* Traps
* Hidden corridor


