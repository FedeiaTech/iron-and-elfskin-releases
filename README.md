# Iron & Elfskin

Juego de estrategia en tiempo real y gestión de recursos, en 3D isométrico con personajes de papel recortado. Controlas a un orco capataz que dirige a una cuadrilla de goblins: talan árboles, recogen bayas, cazan conejos y jabalíes, construyen la aldea y llevan todo al almacén. Cada noche llega el Jefe de Guerra a cobrar su tributo.

Este repositorio publica las versiones jugables y guarda capturas de cada una, para comparar cómo cambia el juego de una versión a otra. El código fuente está en un repositorio privado.

![Aldea en la versión 0.1.0-alpha](capturas/v0.1.0-alpha/01-aldea.png)

## Descargas

Las descargas están en la sección [Releases](../../releases).

| Plataforma | Archivo | Requisitos |
|---|---|---|
| Windows | `IronAndElfskin-0.1.0-alpha-windows.exe` | Windows de 64 bits |
| Android | `IronAndElfskin-0.1.0-alpha.apk` | Android 7 o superior, 64 bits (arm64) |

En Windows el ejecutable no está firmado, así que SmartScreen puede mostrar un aviso. Para abrirlo, pulsa "Más información" y luego "Ejecutar de todas formas".

En Android el APK se instala a mano: hay que permitir la instalación desde fuentes desconocidas. Está firmado con una clave de depuración, sirve para probar la alfa y no se puede publicar en Google Play.

## Cómo se juega

El orco no da órdenes desde lejos. Tiene que estar cerca de lo que quiere que hagan los goblins.

- Haz clic en un árbol, un arbusto de bayas o un animal y el goblin libre más cercano va a trabajar.
- Lo que juntan los goblins entra al inventario cuando lo dejan en el almacén.
- Los goblins a veces se duermen o se quedan charlando con la elfa. El grito del orco los pone a trabajar de nuevo.
- Al hacer clic en un goblin se abre su panel. La flecha lo manda a un lugar o a una tarea concreta. El corazón lo empareja con un goblin del otro sexo: se encuentran bajo un corazón y al día siguiente nace un bebé, que a la mañana siguiente ya es adulto.
- Al atardecer los goblins terminan lo que estaban haciendo y vuelven a la choza.
- De noche se paga el tributo y se elige una mejora para el día siguiente. Si no pagas tres veces, pierdes.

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

Los controles táctiles aparecen solos en el celular. En PC se pueden activar desde Opciones > Controls.

## Versiones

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
