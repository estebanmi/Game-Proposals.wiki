* Tipo: Shooter Vertical de naves
* Referencias: [1942](https://www.youtube.com/watch?v=WRnn-bhv-AE), [Braid](https://www.youtube.com/watch?v=uqtSKkyJgFM), [SuperHot](https://www.youtube.com/watch?v=vrS86l_CtAY)

### Idea:
El jugador pilota una nave dentro de un agujero negro enfrentándose a cientos de enemigos. El tiempo se ve afectado por varias mecánicas, algunas controladas por el jugador y otras, no

![](https://media.fromthegrapevine.com/assets/images/2015/8/interstellar-black-hole.jpg.480x0_q71_crop-scale.jpg)

### Principales mecánicas:

Hay dos líneas de tiempo, la de la partida y la del jugador. 

* **Game Time Line (GTL):** Es la velocidad de la partida y su longitud. Se representa con una línea y se marca al jugador sobre ella. Se pueden encontrar diferentes fases: Normal y Marcha atrás. El jugador avanza por esta línea aunque por la fase de "marcha atrás" el juego se reproduzca al inverso. El multiplicador indica el estado de los "Time Combos" y la barrita de al lado el progreso hasta el siguiente "Time Combo" 

![](https://image.ibb.co/coYMEd/GTL.jpg)

* **Time Combo:** Cada vez que el jugador impacta a un enemigo tiene un periodo de tiempo para matar a otro, acumula un punto, cada X puntos se aumenta la velocidad de la partida, la potencia de fuego y los puntos conseguidos (varias fases). Ref: [Guitar Hero (Multiplier mechanic)](https://www.youtube.com/watch?v=A6iPN5YbYtg)

![](https://image.ibb.co/dDLU0J/x1x2x3x4.jpg)

* **Danger:** Si el jugador recibe un impacto, entra en estado de "Danger" durante (N + 3)seg, pierde los Time Combo y la Game Time Line se reduce al 30% de la velocidad normal(x1) instantáneamente recuperándose hasta el estado normal(x1) en N segundos 

* **Life Bar:** El jugador tiene una barra de vida que limita la cantidad de veces que puede entrar en "Danger". Si se agota la "Life Bar" el jugador retrocede instantáneamente X segundos en la "Game Time Line". REF: [U.N. Squadron (min 1:52)](https://www.youtube.com/watch?v=yHZm4YD-xzA)

* **Distortion:** Si el jugador recibe un impacto durante el estado de "Danger" se guarda un CheckPoint y el jugador retrocede en la GTL. Todo se reproduce invertido(Los enemigos se reconstruyen, las balas vuelan hacía, la puntuación se pierde,...). Cuando el jugador consigue un "Time Combo" se elimina la "Distortion" y el jugador vuelve al "CheckPoint"

* **Regnad:** Si el jugador recibe un impacto durante la "Distortion" puede entrar en "Danger" otra vez. Esto es lo que llamaremos "Regnad". Si recibe un impacto durante esta fase retrocede instantáneamente X segundos en la "Game Time Line"

* **Time Buff:** El jugador dispone de una barra de energía para gastar en aumentar su velocidad de movimiento y cadencia de disparo durante pocos segundos. Se acumula. Como mucho podría usarla dos veces a la vez, aunque algún item podría evitar este límite. Se usaría para esquivar rápidamente y/o aumentar el daño inflingido
 
* **Time Debuff:** Algunos poderes enemigos (o minas) pueden mermar la velocidad de acción del jugador, reduciendo su velocidad y cadencia de disparo

* **WormHole:** Cuando aparecen el jugador puede entrar en ellos para saltar por la Game Time Line. Normalmente están ocultos y algunos eventos los rebelan. Es posible que te lleven hacia atrás en la GTL

![](https://pre00.deviantart.net/0914/th/pre/f/2015/149/d/e/a_psuedo_realistic_wormhole_by_likeonions-d8v8dp0.png)

***

### Enemigos (provisional, por acotar)

* **Distortion:** Algunos enemigos pueden causar "distortion" directamente
* **Distorted:** Algunos enemigos se pueden reproducir invertidos (Se reconstruyen, vuelven sus balas...). Destruir un enemigo que se está reproduciendo invertido desaparece con un destello (No se fragmenta)

* **Spawn:** Los enemigos aparecen de diferentes formas:
    * Desde arriba
    * Desde los lados
    * Desde abajo
    * Desde otro plano (se ven venir como si estuvieran debajo del agua)
    * Desde la cámara (caen en picado)
    * Aparecen de repente en cualquier punto
    * Se reconstruyen (Distorted)
* **Escudos:** Algunos enemigos pueden tener escudos (necesitan más impactos para ser derribados)
* **Matriz Protectora:** Algunos enemigos protegen las naves de su alrededor (hay que matarlos antes)
* **Disparo:** Algunos enemigos disparan balas al jugador
* **Ráfagas:** Algunos enemigos disparan ráfagas de balas al jugador
* **Kamikaze:** Algunos enemigos se lanzan contra el jugador
* **Explosivo:** Algunos enemigos crean una explosión de área al morir
* **Fragmentable:** Algunos enemigos son tan peligrosos al explotar que si se reconstruyen marcha atrás pueden ser muy peligrosos (mejor no matarlos)
* **Meteoritos:** Flotan sin control (destruibles)
* **Minas:** Explotan por proximidad (pueden causar "distortion" o "Debuff")

***
### Loot
Al matar enemigos y/o objetos existe la posibilidad de que dejen un "Item" al azar. Las probabilidades de que caigan y su rareza la determina el multiplicador de "Time Combo"

### Items (muy provisional)

* **Láser:** Arma nueva. Mucho daño. Aumenta con el tiempo fijado en el blanco. Sin Área de efecto (100ue)
* **Misiles guiados:** Arma nueva. Persigue a lo enemigos. Área de efecto reducida (30u)
* **Misiles de fragmentación:** Dispara un misil que estalla a media distancia. Gran área de efecto (10u)
* **Overcharge:** Durante unos segundos el jugador multiplica la capacidad "Time Buff" (x2, x4)
* **Light Speed:** Durante unos segundos multiplica los "Time Combo" y la velocidad del juego (x2)
* **Time Anomaly:** Durante unos segundos se invierte la GTL 
* **Big Bang:** Destruye todos los enemigos y balas en pantalla
* **WormHole:** Debería estar aquí?
* **Back Time:** El jugador reproduce (automáticamente) todas sus acciones 3 seg hacía atrás, recuperando vida y recursos
* **Alien Sample:** Puntuación extra
* **Escudo:** Protege al jugador de un impacto

### Rareza

Los objetos pueden tener 4 rarezas:
* Normal (Blanco): uso normal
* Raro (Azul): uso aumentado
* Épico (Púrpura): uso muy aumentado
* Legendario (Naranja): uso muy aumentado y capacidad adicional
(Por determinar como afecta la rareza a cada Item, Ej: Un WormHole Legendario teletransporta al jugador al Boss final (Si hay más de un nivel podría adelantarlos))


***

### Boss

...

***

### UI

* La pantalla del jugador se va rompiendo con la vida que baja
* Camera shake al recibir impactos
* Vibracion del mando que aumenta con la velocidad