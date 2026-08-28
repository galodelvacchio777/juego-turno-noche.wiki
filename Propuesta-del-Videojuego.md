# **PROPUESTA VIDEOJUEGO TURNO NOCHE**

## **1. INTRODUCCIÓN**
El proyecto es un videojuego de terror, inspirado en la atmósfera y las mecánicas de interacción de novelas visuales como Corpse Party, con mecánicas de exploración en una perspectiva aérea (top-down). El jugador se sumerge en una experiencia de exploración narrativa donde el entorno escolar —la Escuela Técnica N° 35— se transforma en el escenario de sucesos inexplicables, especialmente al cambiar la jornada académica al turno noche. El núcleo de la jugabilidad reside en la exploración del entorno, la resolución de misterios y la toma de decisiones críticas a través de un sistema de diálogos interactivos que impactarán directamente en el desarrollo y desenlace de la historia.
La historia comienza con el jugador, un estudiante de la institución, que es repentinamente asignado al turno noche. Al ingresar al edificio en este horario inusual, la escuela ya no se siente como el entorno conocido y cotidiano; los pasillos se vuelven laberínticos, la iluminación es escasa y una sensación de opresión constante domina el ambiente. El objetivo principal es descubrir qué secretos oculta la escuela durante la noche y encontrar la forma de salir antes de quedar atrapado para siempre en una dimensión de la que otros no lograron escapar. A través de la interacción con otros estudiantes atrapados (NPCs) y la recolección de pistas, el jugador deberá desentrañar la historia oculta de la institución, tomando decisiones que determinarán si logrará sobrevivir o si se quedará encerrado.

### **1.1 Objetivo**
El objetivo del trabajo es desarrollar un videojuego 2D para PC de tipo Single Player (un solo jugador), enfocado en la exploración y la narrativa interactiva de terror, ambientado en el edificio de la Escuela Técnica N° 35. El proyecto está inspirado en el estilo de diálogos y toma de decisiones de juegos tipo Corpse Party, con mecánicas de exploración en una perspectiva aérea (top-down).
Este videojuego será programado íntegramente en Java, utilizando la versión 21, e integrará el framework LibGDX en su versión 1.14.2. El propósito principal del proyecto es fortalecer las habilidades de investigación y el aprendizaje autónomo, aplicando de forma transversal los conocimientos de programación, eventos lógicos y la persistencia de datos adquiridos durante el año escolar para llevar a cabo el desarrollo completo de un software de entretenimiento.
A través de esta experiencia, se busca profundizar en el uso de herramientas específicas como Scene2D para la gestión de interfaces de diálogo, Tiled para el renderizado de los mapas del colegio, y el motor relacional SQLite para la administración de la persistencia de datos local. La integración con la base de datos se implementará mediante la API JDBC (Java Database Connectivity), aplicando el lenguaje de consultas estructuradas (SQL) para automatizar el guardado y la carga de partidas a través de un sistema de checkpoints funcionales, el inventario del jugador y el progreso de los hitos narrativos. SQLite y JDBC están previstos para la persistencia de datos y se integrarán formalmente mediante las dependencias correspondientes de Gradle en la etapa de desarrollo de la base de datos. Es importante destacar que esta base de datos funcionará de forma completamente local y embebida dentro de la aplicación del juego; es decir, no requerirá conexión a internet, instalación de software de terceros ni conexión a un servidor externo. 

![Figura 1 - Imagen del juego Corpse Party ](https://www.image2url.com/r2/default/images/1787685510222-da050234-d106-4975-a79d-996452cf87b9.png)
  
  Resumen del juego Corpse Party: 
  https://www.youtube.com/watch?v=jXsrOVYQxc8


### **1.2 Alcance del Proyecto**
El proyecto tiene como alcance el desarrollo de un videojuego de terror psicológico en 2D, con perspectiva top-down, para un solo jugador. Se llevará a cabo íntegramente en Java, utilizando el framework LibGDX y el módulo Scene2D para la gestión de interfaces. El desarrollo se organiza en dos niveles de complejidad para garantizar el cumplimiento de los plazos:

### **1.2.1 Alcance mínimo** 
Este alcance mínimo garantiza que el jugador tenga una experiencia básica pero completa de exploración narrativa. Se define mediante los siguientes elementos jugables y técnicos:
* **Entorno y Mapas:** Creación de un entorno explorable básico compuesto por dos áreas principales: el hall (patio interno) y el patio externo.
* **Sistema de Diálogos:** Implementación de un sistema de diálogos funcional y lineal (sin opciones de respuesta ramificadas).
* **Personajes No Jugables (NPCs):** Inclusión de al menos dos o tres NPCs con comportamientos programados unidireccionales para transmitir mensajes y pistas esenciales para la historia.
* **Condición de Victoria:** El jugador debe encontrar una llave oculta en el escenario que le permita abrir la puerta de salida principal del colegio, activando el evento de cierre de la partida.
* **Condición de Derrota:** En esta versión inicial, el juego se limitará a una exploración lineal y narrativa sin estados de Game Over físicos o penalizaciones por decisiones.
* **El Personaje:** Un personaje base con un sprite/modelo simple (animación básica de caminata o idle).
* **Sistema de Movimiento:** Movimiento bidimensional estándar (arriba/abajo/izquierda/derecha usando WASD o flechas) con colisiones básicas para no traspasar paredes.
* **Identificación del guardado:** Se usará un número único para identificar la partida del jugador.
* **Ubicación en el mapa:** Para que el personaje reaparezca exactamente en el último checkpoint que tocó, la base de datos guardará su posición exacta en el mapa mediante dos números (las coordenadas X e Y).
* **Progreso de la partida:** Se guardará un número que represente el nivel o la pantalla en la que se quedó, y otro número para acumular la cantidad de pistas encontradas que juntó hasta ese momento.

### **1.2.2 Alcance Deseable**

Una vez consolidada la versión base, se prevé la incorporación de las siguientes funcionalidades para incrementar la profundidad del juego:
* **Ampliación del Mapa:** Incorporación de entornos adicionales como el laboratorio de computación y el patio de educación física, buscando ampliar el espacio de exploración.
* **Sistema de Diálogos Ramificados:** Implementación de un árbol de decisiones en los diálogos, permitiendo que el jugador elija respuestas que afecten directamente el desenlace de la historia.
* **Condición de Derrota (Game Over):** El juego contará con un estado de derrota definitivo si el jugador toma una decisión narrativa incorrecta que lo guíe a un "Mal Final" (Dead End), deteniendo la simulación y forzándolo a cargar la partida desde el último checkpoint
* **El Nivel de Perspicacia (o "Claridad Mental"):** es un sistema de estadísticas interno diseñado para medir la agudeza investigativa del personaje a medida que avanza en la historia. A mayor perspicacia (obtenida al leer notas u observar escenarios), el jugador podrá interpretar correctamente señales sobrenaturales, descubrir pasadizos ocultos o detectar falsas pistas entregadas por entes hostiles. 
* **Mecánicas Avanzadas de NPCs:** Desarrollo de un sistema de reclutamiento de aliados con habilidades específicas (fuerza, inteligencia, labia), que permitirán al jugador resolver desafíos de diversas formas según los personajes reclutados.
* **Múltiples Desenlaces (Estructura Multifinal):** Inclusión de al menos tres finales distintos (Final Bueno, Final Malo y Final Verdadero), determinados por el nivel de perspicacia alcanzado, los objetos clave recolectados en el inventario y las decisiones críticas tomadas. 
* **Evolución de la Atmósfera Visual y Sonora:** Implementación de efectos que ambientan la atmósfera del mapa al estilo de una novela de terror/suspenso  y un sistema de audio dinámico en LibGDX donde la música aumente su intensidad en base a la cercanía de un evento paranormal. 
* **Interacciones Avanzadas:** Elementos interactivos, interruptores o palancas que abren zonas secretas. 
* **Interacciones Básicas:** Traspasar puertas/portales para cambiar de nivel o pantalla. Recolección automática de objetos (pistas). Bloqueo por obstáculos estáticos. 
* **Guardar Ajustes del Menú:** Se guardará la configuración técnica que elija el jugador, como el nivel de volumen del juego (música y sonidos) y si prefiere jugar en pantalla completa o en modo ventana. Así, el juego recordará sus preferencias cada vez que se inicie.
* **Guardar Logros o Desbloqueos Simples:** Se agregará la capacidad de recordar si el jugador ya realizó una acción clave e irreversible en el mapa, como haber derrotado a un jefe, haber abierto una puerta con llave o haber desbloqueado una habilidad especial. El alcance deseable proporciona una experiencia rica y variada con múltiples salas y diversos elementos de juego.

### **1.3  Temas a investigar** 

* **LibGDX:** Investigar cómo utilizar el framework LibGDX para desarrollar el juego. Esto incluye entender su arquitectura, las herramientas que proporciona para la creación de gráficos 2D, manejo de eventos y el ciclo de vida de la aplicación.
* **Módulo Scene2D (LibGDX):** Investigar el uso de Scene2D para la estructuración y diseño de interfaces de usuario complejas, enfocándose en la creación de las cajas de texto dinámicas, retratos de personajes y menús interactivos requeridos para el sistema de
novela visual y toma de decisiones.
                                   **Herramientas de Desarrollo y Plataformas de Despliegue**
* **Software Tiled:** Explorar el uso del software Tiled para construir los diferentes sectores y pasillos interactivos de la institución escolar, utilizando capas de tilesets y objetos lógicos del juego. Esto incluye cómo integrar y renderizar de forma nativa estos mapas ortográficos dentro de LibGDX.
* **Planeamiento de Mapas Escolares:** Estudiar herramientas de diseño o diagramación estructural que nos permitan planificar la distribución lógica de las aulas, oficinas y pasillos de la escuela, definiendo las conexiones lógicas, llaves requeridas y nudos narrativos que restringen el paso entre sectores.

**Assets para su Utilización en el Proyecto**
* **Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites en perspectiva top-down 2D y tilesets de ambientación tétrica que se adapten al estilo visual y a la atmósfera de misterio del juego.
* **Animaciones:** Aprender a crear y gestionar las hojas de sprites (spritesheets) para las animaciones de movimiento de los personajes al explorar el entorno escolar.

**Música y Efectos Sonoros**
* **Bancos de Sonido:** Identificar recursos digitales donde se puedan obtener piezas musicales de suspenso y efectos sonoros ambientales (pasos, puertas abriéndose, ruidos extraños) libres de derechos o con las licencias adecuadas para construir la tensión psicológica.
* **Integración de Sonido en LibGDX:** Investigar cómo incorporar, reproducir en bucle y manejar el volumen de la música de fondo y los efectos sonoros en tiempo real dentro del juego usando las herramientas nativas de LibGDX.

**Gestión del Proyecto**
* Control de versiones: Aprender a usar sistemas de control de versiones como Git (junto a plataformas como GitHub) para gestionar el código fuente, fusionar el trabajo de los integrantes y mantener un registro ordenado del progreso del proyecto.
* Metodología y Herramienta de Organización: Incorporación explícita de GitHub Projects como entorno centralizado para la planificación del desarrollo. Se utilizará la metodología de tablero Kanban para visualizar el flujo de trabajo mediante columnas dinámicas que identifiquen claramente los estados de avance de cada tarea (Por hacer, En progreso, En revisión y Terminado).
* Administración de Tareas mediante Issues: Organización y división del trabajo a través de la creación de Issues dentro de GitHub, donde cada tarjeta tendrá asignados de forma transparente sus responsables, etiquetas de prioridad y descripciones técnicas para garantizar el cumplimiento de los objetivos.

**Base de datos**
Para que el jugador no pierda su progreso al cerrar el juego, se investigará cómo guardar la información de manera segura en la computadora local. En lugar de usar archivos de texto simple, se utilizará una base de datos para organizar la información de las partidas. SQLite y JDBC están previstos para la persistencia local de datos y se integrarán formalmente en Gradle en la etapa correspondiente.



## **2. DESCRIPCIÓN DE LA PROPUESTA**

La experiencia de juego se desarrolla de forma cronológica y lineal a través de una noche atrapados en la institución. La partida inicia inmediatamente después de que el protagonista elegido ingresa a las instalaciones de la Escuela Técnica N° 35 en el inusual turno noche, las puertas de la entrada principal se sellan de forma sobrenatural y el jugador toma el control en el Hall Central (Patio Interno). En esta primera zona, el objetivo es familiarizarse con los controles básicos de movimiento y examinar los primeros objetos interactivos para notar que el espacio escolar ha sido alterado. El silencio absoluto se interrumpe al interactuar con el primer NPC: un compañero de clase aterrorizado que actúa como punto de partida narrativo, revelando que la escuela está atrapada en un bucle temporal y que la única forma de escapar es encontrar la Llave Maestra que custodia el sector.

Una vez obtenida la información inicial, el jugador se ve forzado a explorar el Patio Externo en busca de pistas. En esta transición, el entorno se vuelve más hostil; el mapa mostrará escombros y caminos bloqueados que obligarán al usuario a buscar rutas alternativas. En el Patio Externo, el personaje interactúa con elementos del escenario como notas escolares rotas esparcidas por el suelo, que funcionan como el inventario local de pistas. Aquí se encuentra el segundo NPC (un espectro o un estudiante rezagado) que pondrá a prueba la perspicacia del jugador mediante el sistema de diálogos de Scene2D. Este personaje entregará un fragmento de diario que detalla el patrón para resolver el acertijo del Hall, pero también intentará confundirlo con pistas falsas si el jugador no analiza críticamente el texto.

Finalmente, tras haber recolectado las pistas clave y resolver el misterio ambiental de los pasillos, el jugador descubrirá la ubicación de la Llave Maestra de la Escuela oculta en un lugar específico del Hall que antes se encontraba sellado. Al recoger la llave, se activa un evento lógico global (trigger) que cambia la música ambiental a una melodía de máxima tensión y activa un evento de persecución o urgencia psicológica. El jugador deberá guiar al personaje de regreso a la puerta de la entrada principal en el Hall Central. Al interactuar con la puerta poseyendo la llave en el inventario, se ejecuta la secuencia de cierre: un cuadro de texto final describe la huida hacia el exterior mientras la pantalla se funde a negro, consolidando la Condición de Victoria y desplegando los créditos del juego.


### **2.1 Controles del Juego**

* **Movimiento:** Teclas de flechas (↑, ↓, ←, →) o WASD para el desplazamiento del personaje en el entorno escolar 2D.
* **Interacción:** Tecla "E" para examinar objetos del escenario, abrir puertas o recoger pistas clave para la investigación.
* **Gestión de Diálogos:** Tecla "Espacio" o "Enter" para avanzar en los cuadros de texto de la interfaz de novela visual.
* **Selección de Decisiones:** Uso del cursor (mouse) para elegir entre las opciones de diálogo presentadas en pantalla (implementado mediante Scene2D).
* **Menú de Pausa / Opciones:** Tecla "Esc" para acceder al menú de configuración y gestión de la partida.
* **Acceso a Inventario/Notas:** Tecla "TAB" para consultar el registro de pistas obtenidas o el estado actual de la investigación.


### **2.2 Mecánicas de Juego**


* **Exploración de Entorno:** El jugador recorre libremente las instalaciones escolares, interactuando con elementos del escenario (mapas ortográficos) para descubrir áreas ocultas y avanzar en la trama.
* **Sistema de Novela Visual:** La narrativa se desarrolla a través de cuadros de texto interactivos. La progresión depende de la lectura de pistas y la recolección de información relevante en el escenario.
* **Toma de Decisiones Críticas:** El jugador enfrentará momentos donde sus elecciones modificarán el flujo de la historia y el desenlace de la experiencia, utilizando la interfaz de Scene2D para gestionar estas ramificaciones.
* **Gestión de Inventario (Pistas):** Sistema para almacenar objetos encontrados y documentos que sirven como herramientas para resolver acertijos o desbloquear nuevas zonas.
* **Atmósfera de Investigación:** La mecánica principal se basa en la observación y la interpretación de los hechos dentro de la escuela, evitando mecánicas de combate directo en favor de la resolución de misterios y la tensión ambiental.




### **2.3 Reglas y Objetivos**

**Objetivo del Juego:** El objetivo central consiste en la reconstrucción del expediente del caso mediante la exploración exhaustiva de las instalaciones de la Escuela Técnica N° 35. El jugador debe recolectar la totalidad de los fragmentos de información, testimonios y objetos ocultos en el entorno para desvelar la verdad detrás de los eventos sobrenaturales que afectan a la institución.


**Exploración y Desarrollo de Perspicacia:** La jugabilidad se basa en la búsqueda sistemática de pistas y la resolución de enigmas ambientales. A medida que el usuario interactúa con el entorno y recolecta documentos, el personaje incrementa su "Nivel de Perspicacia". Esta mecánica permite al jugador interpretar correctamente señales sobrenaturales, descifrar notas antiguas y acceder a áreas previamente restringidas dentro de la escuela.
Los dos personajes se desenvolverán dentro del mismo mapa base. Esto significa que, independientemente de la elección realizada al inicio de la partida, la exploración tendrá lugar en el mismo entorno físico de la Escuela Técnica N° 35, compartiendo el hall y el patio externo como escenario principal. Esta decisión técnica permite que ambos personajes interactúen con los mismos objetos y pistas, aunque sus perspectivas narrativas y diálogos puedan variar según el protagonista elegido.

**Unidad de Escenario y Diálogos:** No existen mapas separados ni introducciones individuales. Al comenzar la partida, sin importar la vestimenta seleccionada por el jugador, el motor del juego carga la misma escena inicial, activa los mismos eventos y ejecuta exactamente las mismas líneas de diálogo con los NPCs.
**Flujo del Desarrollo:** Este enfoque garantiza que el flujo del juego sea totalmente unificado desde el segundo cero. La única variable que cambia al cargar el mapa es el archivo de texturas o sprites asignado al personaje, evitando duplicar código de escenas o bifurcar la lógica de la historia de manera innecesaria.





### **2.4 Personajes y Elementos**

**Personajes Jugables:** El jugador podrá elegir entre 2 personajes al inicio de la partida.

 
<img width="462" height="269" alt="Captura de pantalla 2026-08-26 213909" src="https://github.com/user-attachments/assets/3b47f2e3-b2b0-4cf4-8248-188560d16f44" />
  
  Figura 2 Personajes 
  Imagenes hechas con IA (Gemini)

**Pantalla de Selección y Trasfondo Histórico:** Antes de iniciar el juego, la interfaz mostrará a ambos personajes junto a una descripción textual exclusiva para cada uno. Estas biografías detallan trasfondos distintos y motivos particulares de por qué están ahí. Esta es la única sección del juego donde se diferencian sus narrativas, sirviendo para ambientar al jugador y darle contexto a su elección. Cabe destacar que, una vez iniciada la partida, ambos personajes compartirán el mismo mapa base, la misma lógica general de juego, los mismos ítems clave y el mismo desarrollo de la trama principal para garantizar la viabilidad y consistencia del código del proyecto. 

Diferencia de Vestimenta: A nivel visual, cada protagonista cuenta con su propia hoja de sprites , reflejando un diseño de vestimenta único que los distingue estéticamente en pantalla durante toda la partida.

Unificación en el Gameplay y Diálogos: Una vez seleccionado el personaje, las diferencias terminan. Ambos inician en el mismo mapa exacto y comparten la misma lógica de programación (movimiento, colisiones y guardado en SQLite). Además, los diálogos con los NPCs y el desarrollo de la historia dentro del juego son idénticos para ambos, garantizando un desarrollo unificado y optimizado.

**Personajes No Jugables (NPCs):**
* **Aliados:** Estudiantes encerrados que asisten al jugador proporcionando pistas reales.
* **Enemigos:** Entidades que no dañan físicamente en el alcance mínimo, pero que pueden confundir entregando pistas falsas.


### **2.5 Tácticas de Trabajo**

**División de Tareas entre Integrantes:**

* **Galo Del Vacchio:** Responsable principal del diseño lógico de la arquitectura del juego en LibGDX. Se encargará de la programación del motor de movimiento top-down, la implementación de colisiones, el diseño de mapas en Tiled y la codificación de los eventos dinámicos y triggers de exploración en el escenario de la Escuela Técnica N.º 35.
* **Mateo Maccarrone:** Responsable principal de las interfaces de usuario y persistencia de datos. Se encargará del desarrollo de la UI del sistema de novela visual utilizando el módulo Scene2D (cuadros de diálogos, decisiones y menús), junto con el diseño, normalización y programación del sistema de guardado de partidas y checkpoints en la base de datos local SQLite mediante JDBC.

**Organización y Seguimiento de Tareas:** Para la gestión, asignación y seguimiento del proyecto, el equipo utilizará la herramienta GitHub Projects mediante un Tablero Kanban digital. Esto nos permite dividir el trabajo en columnas según el estado de cada tarea (como Pendiente, En Proceso o Terminado). Así, cuando subamos los cambios de código al repositorio mediante los commits, podemos actualizar el tablero para saber exactamente qué está haciendo cada uno y qué falta terminar para llegar bien con las entregas. 


### **2.6 Planificación por Etapas de Desarrollo**

Prototipo inicial:
* Configuración del entorno en IntelliJ IDEA con Gradle y el ciclo de vida de LibGDX.
* Implementación de la cámara ortográfica y lógica de movimiento top-down en 2D.
* Diseño y carga de un mapa simple (hall/patio) mediante archivos .tmx usando Tiled Map Editor.
Sistema de diálogos:
* Estructuración de la interfaz gráfica (UI) mediante el módulo Scene2D.
* Creación de cuadros de texto dinámicos (Tables y Labels) y retratos de personajes.
* Programación del avance de diálogos por teclado y detección de proximidad para iniciar la interacción con NPCs o elementos del entorno.
Exploración:
* Implementación de colisiones físicas en las paredes y objetos del colegio técnico.
* Programación de puertas (triggers de acceso) y objetos interactivos del escenario.
* Desarrollo de la lógica para la recolección de pistas y el sistema de inventario local.
Base de datos:
* Integración del motor SQLite mediante la API JDBC para la persistencia local.
* Programación del guardado de progreso narrativo (flags lógicos) y coordenadas (X, Y) del jugador en puntos de control o checkpoints.
* Sincronización del guardado de inventario y la función de carga de partida al reiniciar el juego.
* Es importante destacar que esta base de datos funcionará de forma completamente local y embebida dentro de la aplicación del juego; es decir, no   requerirá conexión a internet, instalación de software de terceros ni conexión a un servidor externo. 

Para garantizar que el jugador no pierda su progreso al cerrar el juego, la información de las partidas se gestionará mediante una base de datos relacional local en lugar de archivos de texto simple.

**Nota de integración:** SQLite y el controlador JDBC están previstos para la persistencia local de datos y se integrarán formalmente en el archivo de configuración `build.gradle` durante la etapa correspondiente del desarrollo. La base de datos funcionará de forma completamente local y embebida dentro de la aplicación (no requiere internet ni servidores externos).

#### A. Estructura de Tablas y Datos Almacenados

* **Tabla `Jugador`**
  * **Propósito:** Almacenar la información general y el estado del personaje en la partida.
  * **Campos:**
    * `id_jugador` (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador único.
    * `nombre` (TEXT): Nombre o apodo del jugador.
    * `vida_actual` (INTEGER): Cantidad de puntos de salud restantes.
    * `posicion_x` (REAL): Coordenada X del personaje en el mapa al guardar.
    * `posicion_y` (REAL): Coordenada Y del personaje en el mapa al guardar.
    * `nivel_actual` (INTEGER): Nivel o pantalla donde se encuentra.

* **Tabla `Partida` (Checkpoints / Progreso)**
  * **Propósito:** Registrar el estado del progreso narrativo y tiempo de juego.
  * **Campos:**
    * `id_partida` (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador único de la partida.
    * `id_jugador` (INTEGER, FOREIGN KEY): Referencia al jugador.
    * `checkpoint_id` (INTEGER): Último punto de control alcanzado.
    * `tiempo_jugado` (INTEGER): Tiempo acumulado de juego en segundos.
    * `fecha_guardado` (TEXT / DATETIME): Estampa de tiempo del último guardado.

* **Tabla `Inventario`**
  * **Propósito:** Registrar los objetos y pistas recolectados.
  * **Campos:**
    * `id_item` (INTEGER, PRIMARY KEY, AUTOINCREMENT): Identificador único del registro.
    * `id_jugador` (INTEGER, FOREIGN KEY): Referencia al jugador.
    * `nombre_item` (TEXT): Nombre del objeto (ej. "Llave", "Pista 1").
    * `cantidad` (INTEGER): Cantidad disponible del objeto.


#### B. Operaciones Principales de la Base de Datos (Sentencias SQL)

La integración mediante la API **JDBC** ejecutará las siguientes operaciones principales:

1. **Creación e Inicialización:**
   * Ejecución de sentencias `CREATE TABLE IF NOT EXISTS` al iniciar el juego si la base de datos local no existe.

2. **Guardar Progreso (Checkpoint / Actualización):**
   * Actualización de posición, salud y nivel del jugador mediante `INSERT` / `UPDATE`:
     sql
     UPDATE Jugador 
     SET posicion_x = ?, posicion_y = ?, vida_actual = ?, nivel_actual = ? 
     WHERE id_jugador = ?;
     
   * Guardado de objetos e inventario:
     sql
     INSERT INTO Inventario (id_jugador, nombre_item, cantidad) 
     VALUES (?, ?, ?);
     

3. **Cargar Partida (Lectura de Datos):**
   * Consulta mediante `SELECT` con `JOIN` para recuperar el estado del personaje, checkpoint y su inventario al reanudar el juego:
     sql
     SELECT j.nombre, j.vida_actual, j.posicion_x, j.posicion_y, p.checkpoint_id 
     FROM Jugador j 
     INNER JOIN Partida p ON j.id_jugador = p.id_jugador 
     WHERE j.id_jugador = ?;
    

4. **Eliminar / Reiniciar Partida:**
   * Ejecución de sentencias `DELETE` para limpiar los registros de una partida si el jugador decide reiniciar la aventura desde cero.

Desarrollo narrativo:
* Mapeo de la trama, pistas obligatorias y eventos de tensión inspirados en Corpse Party.
* Implementación de la toma de decisiones lógicas desde la interfaz de usuario.
* Consolidación de la condición de victoria (llave final y salida) para la resolución del alcance mínimo.
Pulido:
* Gestión de audio nativo de LibGDX para música ambiental en bucle y efectos de sonido (pasos, puertas).
* Ajustes visuales de menús de opciones y refinamiento de animaciones mediante spritesheets.
* Ejecución de pruebas de consistencia (debugging) en las colisiones y la persistencia de datos.


### **2.7 Vista y aspecto gráfico**

El juego utilizará una vista cenital (top-down view) en 2D. Esta elección técnica tiene como
objetivo facilitar la navegación por el entorno de la escuela y la interacción con los elementos del escenario.
En cuanto al apartado gráfico, el proyecto se desarrollará bajo una estética pixel art, la cual será gestionada mediante las herramientas de renderizado integradas en LibGDX. La estructura de los
niveles se definirá a partir de mapas ortográficos, permitiendo organizar el espacio físico de la institución. Para la interfaz de usuario, menús y sistemas de interacción, se empleará el módulo Scene2D, buscando una implementación eficiente de los elementos visuales que acompañarán la experiencia del usuario.
Este enfoque técnico busca asegurar un rendimiento óptimo y una estructura organizada que
permita al equipo de desarrollo escalar las características del juego conforme avance el proceso de creación.


<img width="343" height="220" alt="Captura de pantalla 2026-08-26 214434" src="https://github.com/user-attachments/assets/a1c749f1-4231-4fae-aaaf-a7ee7118f134" />

   Figura 3. Imagen del juego Corpse Party


## 3. **APORTES**

El desarrollo del proyecto aportará varias características y mejoras que lo diferenciarán significativamente de juegos similares como Corpse Party. A continuación, se enumeran las principales aportaciones que hacen de este proyecto un juego único y especial:

**Mecánicas de Juego**

* A diferencia de otros títulos del género survival horror o novelas visuales interactivas, como Corpse Party, donde el progreso suele ser lineal y guiado por eventos preestablecidos sin una gestión activa del entorno, nuestro juego propone una experiencia completamente diferente: la evolución de la partida estará centrada en la resolución interactiva de misterios mediante la deducción y la gestión estratégica de la supervivencia.

**Jugabilidad Basada en Decisiones y Habilidad**

* Desde el comienzo del juego, el jugador será desafiado a tomar decisiones conscientes que alterarán ramificaciones completas de la historia y el destino de los personajes, lo que crea una capa más profunda de inmersión y personalización. Los nudos narrativos y la tensión, aunque constantes, no dependerán de mecánicas de combate directo, sino de las capacidades lógicas del jugador. El verdadero avance provendrá de cómo el jugador elige potenciar y gestionar:
 * **Gestión de Recursos de Supervivencia:** administración estratégica de elementos clave recolectados (como herramientas de acceso, llaves específicas   u   objetos de progresión obligatorios).
 * **Exploración de Entorno y Deducción:** recolección, análisis e interpretación de pistas ocultas dentro de mapas ortográficos para desbloquear nuevas  áreas escolares.
 * **Toma de Decisiones Críticas:** elecciones morales y lógicas en la interfaz de diálogos que modificarán el flujo de la historia y los desenlaces lógicos.
