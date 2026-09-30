<h1>Wiki: Pastor del Caserío</h1>

<p>Bienvenido a la documentación oficial del proyecto <strong>Pastor del Caserío</strong>. En este repositorio encontrarás toda la información técnica y de diseño necesaria para el desarrollo de la Vertical Slice.</p>

<h2>Índice</h2>
<ol>
    <li><a href="#informacion-general">Información General</a></li>
    <li><a href="#sobre-el-proyecto">Sobre el proyecto</a></li>
    <li><a href="#calendarizacion">Calendarización</a></li>
    <li><a href="Game-Design-Document">GDD (Game Design Document)</a></li>
    <li><a href="Technical-Design-Document">TDD (Technical Design Document)</a></li>
    <li><a href="Bibliografia">Bibliografía y referencias</a></li>
</ol>

<hr>

<h2 id="informacion-general">Información General</h2>
<ul>
    <li><strong>Título del proyecto:</strong> Pastor del Caserío</li>
    <li><strong>Descripción breve:</strong> Un juego en el que empiezas con un pequeño rebaño de ovejas y debes hacerlo crecer mientras reparas tu viejo caserío. Cuidas de tu ganado, lo llevas a pastar a fincas cada vez más alejadas y peligrosas, y conforme avanzas desbloqueas gadgets para enfrentarte a nuevas adversidades.</li>
    <li><strong>Género:</strong> Simulación / Aventura / Gestión</li>
    <li><strong>Motor y Plataforma:</strong> Unity (C#) enfocado inicialmente a PC.</li>
</ul>

<hr>

<h2 id="sobre-el-proyecto">Sobre el proyecto</h2>
<ul>
    <li><strong>Objetivos de la experiencia:</strong> Lograr una inmersión profunda que combine la tranquilidad de la gestión de una granja con la tensión táctica de proteger a un rebaño vivo. Las ovejas no son recursos inanimados, sino entidades reactivas que exigen atención constante.</li>
    <li><strong>Estructura del Mundo (Decisión de Diseño):</strong> El equipo debe decidir entre dos enfoques estructurales. El Enfoque A (recomendado) plantea un mundo abierto tipo <em>Metroidvania</em>, donde las zonas se desbloquean progresivamente y el rebaño forma parte de un mundo persistente. El Enfoque B plantea un bucle cerrado de niveles lineales, lo cual reduce la libertad pero facilita la acotación y el pulido del proyecto.</li>
    <li><strong>Estructura del Mapa:</strong> Se divide en tres grandes capas de interacción:
        <ul>
            <li><em>Caserío (HUB):</em> La granja apartada del pueblo. Es el centro de operaciones donde se descansa, avanza el tiempo y se aplican las mejoras estructurales.</li>
            <li><em>Pueblo:</em> El nodo central y social. Aquí el jugador compra suministros, recoge misiones de los NPCs y vende los recursos obtenidos (lana y leche).</li>
            <li><em>Caminos y Fincas:</em> Las zonas de juego activo. Caminos llenos de eventos que conectan con fincas de distinta dificultad donde las ovejas deben alimentarse.</li>
        </ul>
    </li>
</ul>

<hr>

<h2 id="calendarizacion">Calendarización</h2>
<p>El plan de desarrollo se divide en fases secuenciales orientadas a validar primero los sistemas más complejos:</p>
<ul>
    <li><strong>Fase 1 - Prototipado Base e IA (Semanas 1-2):</strong> Desarrollo del <em>FlockManager</em> y <em>SheepAgent</em>. Implementación del sistema de <em>Boids</em> extendido, NavMesh, contagio de emociones (<em>Arousal</em>) y la máquina de estados de las ovejas (pastar, agruparse, huir).</li>
    <li><strong>Fase 2 - Entorno y Bucle de Navegación (Semana 3):</strong> Creación de las tres capas del mapa (Caserío, Pueblo, Finca básica). Implementación del viaje de ida y vuelta, y la condición de victoria de la finca (consumir toda la hierba).</li>
    <li><strong>Fase 3 - Economía y Mejoras (Semana 4):</strong> Integración de la recolección de lana y leche. Creación de la tienda del pueblo y las mecánicas de inversión en el caserío (construcción de vallas, cobertizos y caseta del perro).</li>
    <li><strong>Fase 4 - Sistemas Auxiliares y Peligros (Semanas 5-6):</strong> Integración del sistema climático (viento que empuja, lluvia que limita zonas), el ciclo de día y noche, la aparición táctica de los depredadores (lobos) y el tablón de misiones secundarias.</li>
</ul>