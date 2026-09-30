<h1>Wiki: Pastor del Caserío</h1>

<p>Bienvenido a la documentación oficial del proyecto <strong>Pastor del Caserío</strong>[cite: 91].</p>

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
    <li><strong>Título del proyecto:</strong> Pastor del Caserío[cite: 91].</li>
    <li><strong>Descripción breve:</strong> Un juego de simulación, aventura y gestión en el que el jugador asume el rol de un pastor que debe hacer crecer su rebaño de ovejas, enfrentarse a los peligros del entorno y gestionar recursos para reparar un viejo caserío[cite: 91].</li>
    <li><strong>Género:</strong> Simulación / Aventura / Gestión[cite: 91].</li>
</ul>

<hr>

<h2 id="sobre-el-proyecto">Sobre el proyecto</h2>
<ul>
    <li><strong>Objetivos:</strong> Lograr una experiencia inmersiva que combine el cuidado y gestión de un rebaño mediante una IA compleja, con la exploración en el viaje hacia los pastos[cite: 91].</li>
    <li><strong>Origen de la idea:</strong> Surge de la voluntad de mezclar dinámicas de gestión de granjas con mecánicas de pastoreo activo y aventura[cite: 91].</li>
    <li><strong>Scope:</strong> El desarrollo principal se centra en establecer el bucle base de gestión y pastoreo[cite: 91, 93]. Se plantea una decisión estructural entre un mundo abierto tipo <em>Metroidvania</em> y un bucle cerrado de niveles lineales[cite: 91], priorizándose la creación de las tres capas del mapa: el caserío (HUB), el pueblo central, y los primeros caminos/fincas[cite: 92].</li>
</ul>

<hr>

<h2 id="calendarizacion">Calendarización</h2>
<p>El plan de desarrollo técnico y de diseño se divide en las siguientes fases:</p>
<ul>
    <li><strong>Fase 1 - Prototipado Base e IA:</strong> Implementación del sistema de IA del rebaño (<em>Boids</em>, NavMesh) y controles de pastoreo[cite: 97, 100].</li>
    <li><strong>Fase 2 - Entorno y Mundo:</strong> Creación del Caserío, Pueblo y la primera Finca conectada por su camino[cite: 92].</li>
    <li><strong>Fase 3 - Economía y Bucle:</strong> Implementación del sistema de recursos (leche, lana, dinero), mecánicas de mejora en el caserío y avance del tiempo[cite: 93, 94].</li>
    <li><strong>Fase 4 - Sistemas Auxiliares:</strong> Integración del clima (viento, lluvia)[cite: 95], ciclo día/noche[cite: 96], depredadores (lobos)[cite: 101] y misiones secundarias[cite: 95].</li>
</ul>