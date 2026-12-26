# Iron & Elfskin

Juego de estrategia en tiempo real y gestión de recursos, en 3D isométrico con personajes de papel recortado. Controlas a un orco capataz que dirige a una cuadrilla de goblins: talan árboles, cavan piedra, cazan, aprenden oficios, construyen la aldea y fabrican lo que hace falta. Cada noche llega el Jefe de Guerra a cobrar su tributo.

Este repositorio publica las versiones jugables y guarda capturas de cada una, para comparar cómo cambia el juego de una versión a otra. El código fuente está en un repositorio privado.

![Aldea en la versión 0.1.8-alpha](capturas/v0.1.8-alpha/01-aldea.png)

## Descargas

Las descargas están en la sección [Releases](../../releases).

| Plataforma | Archivo | Requisitos |
|---|---|---|
| Windows | `IronAndElfskin-0.1.8-alpha-windows.exe` | Windows de 64 bits |
| Android | `IronAndElfskin-0.1.8-alpha.apk` | Android 7 o superior, 64 bits (arm64) |

En Windows el ejecutable no está firmado, así que SmartScreen puede mostrar un aviso. Para abrirlo, pulsa "Más información" y luego "Ejecutar de todas formas".

En Android el APK se instala a mano: hay que permitir la instalación desde fuentes desconocidas. Está firmado con una clave de depuración, sirve para probar la alfa y no se puede publicar en Google Play.

## Cómo se juega

El orco no da órdenes desde lejos. Tiene que estar cerca de lo que quiere que hagan los goblins.

- Haz clic en un árbol, un arbusto de bayas o un animal y el goblin libre más cercano va a trabajar.
- Lo que juntan los goblins entra al inventario cuando lo dejan en el almacén.
- Al hacer clic en el almacén se abre una ventana con todo lo guardado.
- Los goblins a veces se duermen o se quedan charlando con la elfa. El grito del orco los pone a trabajar de nuevo.
- Al hacer clic en un goblin se abre su panel. La flecha lo manda a un lugar o a una tarea concreta. El corazón lo empareja con un goblin del otro sexo: se encuentran bajo un corazón y al día siguiente nace un bebé, que a la mañana siguiente ya es adulto.
- Al atardecer los goblins terminan lo que estaban haciendo y vuelven a la choza.
- A las 22:00 el orco empieza a cansarse y aparece una marca de luz en la puerta de su cabaña. Písala para terminar el día. Si a medianoche está lejos, duerme mal donde lo agarre el sueño.
- Al construir, el edificio ocupa varios casilleros. En verde se puede, en rojo hay algo demasiado cerca.
- Al hacer clic en un taller se abre su panel. Ahí eliges qué fabricar: una vez, cinco o sin parar. Los materiales salen del almacén y un goblin lleva el resultado de vuelta.
- Con una escuela construida, el panel de cada goblin permite mandarlo a estudiar. Pasa un día entero sin trabajar y vuelve con un oficio.
- Si ves un duende saliendo de atrás de una roca, va por tu almacén. El grito del orco o un empujón le hacen soltar lo que robó.
- Cuando termina el día se paga el tributo y se elige una mejora para el día siguiente. Si no pagas tres veces, pierdes.

## Controles

### PC

| Acción | Tecla |
|---|---|
| Mover al orco | WASD o flechas |
| Correr | Shift |
| Saltar | Espacio |
| Gritar | Q |
| Interactuar, mandar a trabajar | Clic izquierdo |
| Dejar una tarea en el suelo | Clic derecho |
| Girar la cámara | Z y C |
| Zoom | Rueda del mouse |
| Mover la vista | Botón central del mouse |
| Volver a centrar en el orco | H |
| Siguiente goblin libre | . (punto) |
| Construir | B |
| Opciones | Esc o el engranaje |

### Móvil

| Acción | Gesto |
|---|---|
| Mover al orco | Joystick, abajo a la izquierda |
| Gritar, saltar, correr, goblin libre | Botones de la derecha |
| Interactuar | Tocar |
| Dejar una tarea en el suelo | Mantener apretado medio segundo |
| Zoom | Pellizcar |
| Mover la vista | Arrastrar con dos dedos |
| Ubicar un edificio | Tocar o arrastrar, y confirmar con Build |

Los controles táctiles aparecen solos en el celular. En PC se pueden activar desde Opciones > Controls.

## Versiones

### 0.1.8-alpha (25 de diciembre de 2026)

El orco gana expresiones y se ve de espaldas cuando se aleja, como la elfa.

- Dibujo nuevo del orco visto desde atrás, para cuando camina hacia arriba en la pantalla o en diagonal. Si se queda quieto, vuelve a mirar a la cámara.
- Parpadea cada tantos segundos. Después de las 22:00, cuando está cansado, lo hace más lento y más seguido.
- Al gritar abre la boca y aprieta los ojos.
- Al dar una orden abre la boca un momento.

| | |
|---|---|
| ![El orco camina de espaldas](capturas/v0.1.8-alpha/02-orco-espalda.png) | ![El orco camina de frente](capturas/v0.1.8-alpha/03-orco-frente.png) |
| El orco se aleja | El orco vuelve |
| ![El orco les grita a los goblins](capturas/v0.1.8-alpha/04-orco-grito.png) | |
| El grito del orco | |

Problemas conocidos:

- Los goblins todavía no tienen dibujo de espaldas.
- Sigue pendiente lo que faltaba en las versiones anteriores: medir el rendimiento en distintos celulares, las herramientas en la mano, el ajuste del ritmo, el ataque de los lobos, guardar la partida y el arte provisorio.

### 0.1.7-alpha (25 de diciembre de 2026)

La elfa se ve de espaldas cuando se aleja, y el juego pide menos al celular. Los archivos se reemplazaron el mismo día con las mejoras de rendimiento: si descargaste la 0.1.7 antes, vuelve a bajarla.

Elfa:

- Dibujo nuevo de la elfa vista desde atrás, para cuando camina hacia arriba en la pantalla o en diagonal.
- Al caminar de espaldas, el cabello alterna entre dos dibujos al ritmo de los pasos.
- Vuelve a mostrar la cara cuando se detiene, charla, juega o la choca el orco.

Rendimiento y gráficos:

- Nueva opción de calidad en Opciones > Graphics: Low, Medium y High. En el celular empieza en Medium. Low quita las sombras y es la más rápida.
- El juego calcula menos cosas en cada cuadro, en todas las calidades.
- Ahora se ve el borde blanco de los personajes. Antes la opción estaba activada, pero el borde tenía ancho cero.

| | |
|---|---|
| ![La elfa camina de espaldas](capturas/v0.1.7-alpha/02-elfa-espalda.png) | ![La elfa camina de frente](capturas/v0.1.7-alpha/03-elfa-frente.png) |
| La elfa se aleja | La elfa vuelve |

Problemas conocidos:

- El orco y los goblins todavía no tienen dibujo de espaldas.
- Sigue pendiente todo lo que faltaba en la 0.1.6: medir el rendimiento en distintos celulares, las herramientas en la mano, el ajuste del ritmo, el ataque de los lobos, guardar la partida y el arte provisorio.

### 0.1.6-alpha (25 de diciembre de 2026)

Los goblins y los árboles pasan a ser pintados, y los goblins se mueven según lo que están haciendo.

Goblins:

- Dibujo pintado nuevo para el macho y la hembra, un tercio más grandes que antes.
- Talan, pican, martillan, recolectan y cazan con movimientos propios. También charlan, cortejan, se marean con un empujón y se acuestan a dormir.
- Llevan en las manos lo que van a guardar.

Mundo:

- Árboles pintados que cambian según la zona: abedules, robles, pinos y árboles secos, con hojas y ramas en el suelo.
- Un segundo puente, roto. Por ahora no se puede cruzar ni reparar.
- Los charcos de barro se unen entre sí y se deshacen al tocar el agua.
- La marca que indica dónde ir a dormir es ahora una elipse de rayos con humo, que se abre y desaparece al llegar.

Interfaz:

- Clic en el almacén para ver los recursos en una ventana, con un ícono y un número cada uno. El botón "i" los ordena por tipo o los junta.

| | |
|---|---|
| ![Goblin que lleva leña y otro dormido](capturas/v0.1.6-alpha/02-goblins.png) | ![Bosque de pinos sobre una colina](capturas/v0.1.6-alpha/03-bosque.png) |
| Un goblin lleva leña y otro duerme al lado del árbol | Pinos sobre una colina |
| ![Ventana del almacén](capturas/v0.1.6-alpha/04-almacen.png) | |
| La ventana del almacén, con recursos cargados para la captura | |

Problemas conocidos:

- No se probó en celulares: falta medir el rendimiento y revisar los paneles con pantalla táctil.
- Los goblins trabajan sin herramientas en la mano, salvo la lanza.
- Los bebés goblin, los animales, los arbustos, las rocas y los talleres siguen con arte provisorio.
- El ritmo de la partida no está ajustado: con cuatro goblins cuesta llegar a los edificios avanzados.
- Los lobos merodean de noche, pero no atacan.
- No se puede guardar la partida.

### 0.1.5-alpha (25 de diciembre de 2026)

Llegan los sonidos, los edificios pintados y un terreno con colinas, agua y barro. Esta versión incluye también lo que se preparó como 0.1.4, que no se publicó por separado.

Sonido:

- Efectos para el trabajo, las voces, los animales, los botones y la naturaleza. No hay música.
- Volumen general, de efectos y de ambiente en las opciones.

Edificios:

- La cabaña del orco, las chozas de los goblins, el almacén, la huerta, el secadero, el puente y la fogata tienen dibujo pintado.
- Los edificios ocupan su tamaño real y su base se mezcla con los colores del terreno.
- Lo que tapa al orco se vuelve transparente y conserva su sombra.

Terreno:

- Colinas en capas, como cartón recortado, por las que se puede caminar.
- Corriente nueva en el río y el arroyo, con espuma en las piedras y hojas que flotan.
- El arroyo frena y arrastra a quien lo cruza, con salpicaduras en cada paso. En la laguna solo se puede entrar por la orilla.
- Los pozos de barro ya no cortan el paso: frenan y dejan manchas y huellas al salir. Las de los goblins y los animales chicos son más pequeñas.
- Los puentes se cruzan de punta a punta y no se puede subir por el costado.
- Bosque alrededor del mapa y zonas con vegetación propia.

Imagen:

- Los personajes y los edificios toman la luz de la hora y de las fogatas.
- Desenfoque de maqueta arriba y abajo de la pantalla. Se cambia en Opciones > Graphics y en el celular viene apagado.
- Sombras más suaves en el celular.
- Los árboles del borde inferior de la pantalla ya no se ven cortados.

| | |
|---|---|
| ![Puente pintado sobre el río](capturas/v0.1.5-alpha/02-puente.png) | ![El orco deja huellas de barro](capturas/v0.1.5-alpha/03-barro.png) |
| El puente y la corriente del río | Manchas y huellas al salir del barro |
| ![Orco sobre una colina](capturas/v0.1.5-alpha/04-colina.png) | ![Aldea de noche con la fogata](capturas/v0.1.5-alpha/05-noche.png) |
| Una colina de tres capas | La aldea a las 23:00 |

Problemas conocidos:

- No se probó en celulares: falta medir el rendimiento, sobre todo con las sombras nuevas, y revisar los paneles con pantalla táctil.
- El ritmo de la partida no está ajustado: con cuatro goblins cuesta llegar a los edificios avanzados.
- Los talleres, los animales y las plantas siguen con arte provisorio.
- Los lobos merodean de noche, pero no atacan.
- No se puede guardar la partida.

### 0.1.3-alpha (25 de diciembre de 2026)

La aldea ahora está en un bosque con río y produce sus propios materiales. Esta versión incluye también lo que se preparó como 0.1.2, que no se publicó por separado.

Bosque:

- Río, arroyo y laguna con agua en movimiento. El río se cruza por el puente y el arroyo se puede vadear.
- Pinos, robles, abedules, manzanos y árboles secos para talar. También hay cantera, escombros, arcilla y hierro.
- Cuervos, trepadores azules y colirrojos que llegan, se posan y se van.
- Ciervos y faisanes para cazar. Los goblins tiran lanzas, salvo contra el jabalí, al que enfrentan con la lanza en la mano.
- Duendes que salen de atrás de una roca para robar del almacén.
- Hojas que caen, mariposas, luciérnagas y humo en las chozas.

Aldea:

- 22 edificios nuevos, entre talleres, cocina, molino, huerta, muelle, taberna, curandero y torre de vigilancia.
- Cadenas de producción: por ejemplo, el trigo se muele y con la harina se hace pan.
- Por la mañana los goblins desayunan y se reparten herramientas, ropa y mochilas si hay en el almacén.
- Escuela con ocho oficios: leñador, cantero, cazador, recolector, constructor, cargador, artesano y guardia. Cada uno lleva su sombrero.
- La choza goblin suma un goblin nuevo al terminarla. Ahora también cuesta comida.

| | |
|---|---|
| ![Río con puente](capturas/v0.1.3-alpha/02-rio.png) | ![Goblin cazador apunta a un ciervo](capturas/v0.1.3-alpha/03-caza.png) |
| El río, el arroyo y el puente | Un cazador apunta a un ciervo |
| ![Panel del aserradero](capturas/v0.1.3-alpha/04-produccion.png) | ![Goblins con sombreros de oficio](capturas/v0.1.3-alpha/05-oficios.png) |
| El aserradero con un pedido de tablones | Los ocho oficios |
| ![Panel de construcción](capturas/v0.1.3-alpha/06-construir.png) | |
| Edificios de servicios en el panel de construcción | |

Problemas conocidos:

- El ritmo de la partida no está ajustado: con cuatro goblins cuesta llegar a los edificios avanzados.
- Los paneles nuevos no se probaron en pantallas táctiles.
- Los edificios, los animales y las plantas siguen con arte provisorio.
- No se puede guardar la partida y todavía no hay sonido.
- No está medido el rendimiento en celulares.

### 0.1.1-alpha (25 de diciembre de 2026)

El orco y la elfa estrenan arte pintado, y el día tiene horario.

- Orco y elfa pintados, armados por piezas como títeres de papel. Respiran y mueven todo el cuerpo al caminar y al saltar. Los goblins también tienen dibujo nuevo, distinto para machos y hembras.
- La elfa cambia de cara: parpadea, habla cuando tiene un goblin cerca y se ríe cuando juega. Si el orco la choca, sale empujada como los goblins y se asusta, o se enoja si vuelve a pasar enseguida.
- Reloj en forma de rueda, de 06:00 a medianoche, con una hora de amanecer y una de atardecer.
- Las sombras siguen el recorrido del sol, y de noche las proyectan la luna y la fogata.
- Fogata frente a la cabaña del orco, que se enciende a las 18:00.
- Base iluminada en la puerta de la cabaña para irse a dormir. La elfa también vuelve ahí de noche.
- Los conejos se esconden al anochecer y a partir de las 20:00 aparecen lobos.
- Construcción por casilleros, con aviso en verde o rojo y botones para confirmar en el celular.
- Goblins, bebés y elfa se detienen cuando algo les corta el paso, en vez de seguir empujando.
- Opción para quitar el borde blanco de los personajes, en Opciones > Graphics.

| | |
|---|---|
| ![La elfa juega con un conejo](capturas/v0.1.1-alpha/02-elfa.png) | ![El orco choca a la elfa](capturas/v0.1.1-alpha/03-choque.png) |
| La elfa juega con un conejo | El orco la choca y ella se queja |
| ![Fogata y base encendidas de noche](capturas/v0.1.1-alpha/04-fogata.png) | ![Almacén por construir, en verde](capturas/v0.1.1-alpha/05-construir.png) |
| De noche, la fogata y la base para dormir | Un almacén en un lugar permitido |
| ![Construcción en rojo con controles táctiles](capturas/v0.1.1-alpha/06-movil.png) | |
| En el celular, un lugar demasiado cerca de un árbol | |

Problemas conocidos:

- Los lobos merodean, pero todavía no atacan a nadie por su cuenta.
- Los edificios, los árboles y los animales siguen con arte provisorio.
- Sigue pendiente lo que ya faltaba en la 0.1.0: guardar la partida, el sonido, el secadero, los goblins nuevos por cabaña y el ajuste del tributo.
- No está medido el rendimiento en celulares.

### 0.1.0-alpha (diciembre de 2026)

Primera versión jugable.

- Aldea en 3D isométrico con cámara que gira en pasos de 90 grados.
- Orco capataz con correr, saltar, empujar y gritar. Está armado como un títere de papel: mueve brazos y piernas al caminar y cambia de pose al saltar.
- Goblins que eligen solos la tarea más cercana, rodean los obstáculos, se duermen, charlan y vuelven a la choza al atardecer.
- Elfa que pasea por la aldea, distrae a los goblins y juega con los conejos y los bebés.
- Árboles, bayas, hierbas, conejos y jabalíes. Los recursos se llevan a pie al almacén.
- Panel de construcción, panel de cada goblin, parejas y bebés.
- Ciclo de día y noche con tributo, prestigio y mejoras.
- Controles táctiles para Android.
- Arte provisorio: todos los personajes son figuras genéricas.

| | |
|---|---|
| ![Goblins talando](capturas/v0.1.0-alpha/02-talando.png) | ![Pareja de goblins bajo un corazón](capturas/v0.1.0-alpha/03-pareja.png) |
| Goblins talando un árbol | Una pareja se encuentra bajo un corazón |
| ![Panel del goblin](capturas/v0.1.0-alpha/04-panel-goblin.png) | ![Controles táctiles](capturas/v0.1.0-alpha/05-movil.png) |
| Panel de un goblin con la flecha y el corazón | Controles táctiles en pantalla de celular |

Problemas conocidos:

- Es una alfa: el balance de recursos y tributo todavía no está ajustado.
- La cabaña de goblins sirve de refugio para la noche, pero todavía no suma goblins nuevos.
- El secadero se puede construir, pero aún no procesa pieles.
- No se puede guardar la partida.
- Todavía no tiene sonido.
