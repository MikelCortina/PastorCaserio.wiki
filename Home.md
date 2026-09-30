<h1>Wiki: Pastor del Caserío</h1>

<p>Bienvenido a la documentación oficial del proyecto <strong>Pastor del Caserío</strong>.</p>

<h2>Índice</h2>
<ol>
    <li><a href="#informacion-general">Información General</a></li>
    <li><a href="#sobre-el-proyecto">Sobre el proyecto</a></li>
    <li><a href="#calendarizacion">Calendarización</a></li>
    <li><a href="#gdd-game-design-document">GDD (Game Design Document)</a></li>
    <li><a href="#tdd-technical-design-document">TDD (Technical Design Document)</a></li>
    <li><a href="#bibliografia-y-referencias">Bibliografía y referencias</a></li>
</ol>

<hr>

<h2 id="informacion-general">Información General</h2>
<ul>
    <li><strong>Título del proyecto:</strong> Pastor del Caserío</li>
    <li><strong>Descripción breve:</strong> Un juego de simulación, aventura y gestión en el que el jugador asume el rol de un pastor que debe hacer crecer su rebaño de ovejas, enfrentarse a los peligros del entorno y gestionar recursos para reparar un viejo caserío.</li>
</ul>

<hr>

<h2 id="sobre-el-proyecto">Sobre el proyecto</h2>
<ul>
    <li><strong>Objetivos:</strong> Lograr una experiencia inmersiva que combine el cuidado y gestión de un rebaño (mediante IA compleja de comportamiento) con la exploración y supervivencia en el viaje hacia los pastos.</li>
    <li><strong>Origen de la idea:</strong> Surge de la voluntad de mezclar dinámicas de gestión de granjas con mecánicas de pastoreo activo y aventura, donde el rebaño no es un elemento estático, sino una entidad viva y reactiva.</li>
    <li><strong>Principales referencias e inspiraciones:</strong> Títulos de gestión agrícola y simulación de vida con toques de exploración y aventura, enfatizando la conexión con el entorno natural y las dinámicas de comportamiento emergente (sistemas de <em>flocking</em>).</li>
    <li><strong>Scope:</strong> El desarrollo principal se centra en establecer el bucle base de gestión y pastoreo. Se plantea una decisión estructural pendiente entre un mundo abierto tipo <em>Metroidvania</em> y un bucle cerrado de niveles lineales, priorizándose la creación del caserío (HUB), el pueblo central, y los primeros caminos y fincas operativas con el sistema de IA integrado.</li>
</ul>

<hr>

<h2 id="calendarizacion">Calendarización</h2>
<p>El plan de desarrollo técnico y de diseño se divide en las siguientes fases:</p>
<ul>
    <li><strong>Fase 1 - Prototipado Base e IA:</strong> Implementación del sistema de IA del rebaño (<em>Boids</em>, NavMesh) y controles de pastoreo del jugador.</li>
    <li><strong>Fase 2 - Entorno y Mundo:</strong> Creación de las tres capas del mapa: Caserío, Pueblo y la primera Finca conectada por su camino.</li>
    <li><strong>Fase 3 - Economía y Bucle:</strong> Implementación del sistema de recursos (leche, lana, dinero), mecánicas de mejora en el caserío y el bucle de paso del tiempo.</li>
    <li><strong>Fase 4 - Sistemas Auxiliares:</strong> Integración del clima (viento, lluvia), ciclo día/noche, enemigos (lobos) y sistema de misiones secundarias.</li>
</ul>

<hr>

<h2 id="gdd-game-design-document">GDD (Game Design Document)</h2>

<h3>1. Overview</h3>
<p>El jugador comienza con un pequeño rebaño y un caserío en ruinas. El objetivo es guiar a las ovejas a través de caminos hacia fincas donde puedan pastar, protegiéndolas de depredadores y del clima. Tras alimentarlas, se recolectan recursos (lana y leche) que se venden en el pueblo para comprar mejoras, reparar el hogar y desbloquear herramientas para acceder a pastos más lejanos.</p>

<h3>2. Project pillars</h3>
<ul>
    <li><strong>El rebaño como entidad viva:</strong> Las ovejas reaccionan de manera creíble al entorno, al clima y a las amenazas mediante un sistema emocional de <em>arousal</em>.</li>
    <li><strong>Progresión tangible:</strong> El esfuerzo en el pastoreo se refleja directamente en la restauración visual y funcional del caserío.</li>
    <li><strong>Tensión en el viaje:</strong> Salir de la seguridad de la granja supone un riesgo gestionable; el camino está lleno de peligros ambientales y depredadores.</li>
</ul>

<h3>3. Project flow</h3>
<p>El bucle central (Game Loop) consta de las siguientes etapas:</p>
<ol>
    <li><strong>Caserío (HUB):</strong> Pantalla de gestión. Se descansa, el tiempo avanza 12 horas y se invierte en mejoras de infraestructura (vallas, cobertizos).</li>
    <li><strong>Pueblo:</strong> Zona central pacífica para recoger misiones (Retos/Coleccionables), comprar suministros y vender los recursos obtenidos.</li>
    <li><strong>Camino y Finca (Nivel activo):</strong> 
        <ul>
            <li><em>Ida:</em> Atravesar caminos con eventos y peligros.</li>
            <li><em>Estancia:</em> Proteger a las ovejas hasta que consuman toda la hierba disponible.</li>
            <li><em>Vuelta:</em> Retorno al caserío para asegurar los recursos obtenidos.</li>
        </ul>
    </li>
</ol>

<h3>4. Features y sistemas</h3>
<ul>
    <li><strong>Economía de Recursos:</strong>
        <ul>
            <li><em>Felicidad:</em> Métrica global que se ve afectada por el clima, la comida y el estrés (huidas). Determina la calidad de los productos.</li>
            <li><em>Lana:</em> Se genera pasivamente a lo largo de los días/viajes. Supone grandes saltos económicos.</li>
            <li><em>Leche:</em> Recolección diaria dependiente del tiempo de pasto. Útil para gastos cotidianos.</li>
        </ul>
    </li>
    <li><strong>Mejoras del Caserío:</strong> Inversión en estructuras como vallas (aumentan capacidad), caseta del perro (ayuda en el pastoreo), cobertizos (protección climática) y huertos.</li>
    <li><strong>Sistema de Clima:</strong> Afecta a la jugabilidad. El viento empuja físicamente al rebaño, y la lluvia obliga a buscar zonas a cubierto para poder pastar.</li>
    <li><strong>Misiones y Eventos:</strong> Tablón de retos asíncronos y sistema de coleccionables integrados en las fincas.</li>
    <li><strong>Enemigos (Lobos):</strong> Aparecen desde los bordes del mapa. Generan pánico y obligan a la dispersión del rebaño si no se interviene.</li>
</ul>

<h3>5. Tutorialización + Accesibilidad</h3>
<p>La legibilidad se consigue a través de arquetipos visuales claros generados por el comportamiento emergente del rebaño. El jugador reconoce el estado sin necesidad de menús intrusivos:</p>
<ul>
    <li><em>Rebaño en calma:</em> Ovejas dispersas pastando. (Zona segura).</li>
    <li><em>Rebaño alerta:</em> Agrupación y aumento de velocidad. (Peligro cercano).</li>
    <li><em>Huida en masa:</em> Velocidad máxima y cohesión extrema. (Peligro inminente).</li>
</ul>

<h3>6. Objetivos usuario</h3>
<ul>
    <li><strong>A corto plazo:</strong> Alimentar al rebaño en la finca del día sin sufrir bajas por depredadores o estrés excesivo.</li>
    <li><strong>A largo plazo:</strong> Reparar todo el caserío, expandir el límite máximo de ovejas y dominar las rutas más alejadas del mapa.</li>
</ul>

<h3>7. Controles</h3>
<p>El jugador controla directamente al pastor para moverse por el entorno, usar herramientas (gadgets), colocar el carro de recolección e influir en la posición del rebaño ejerciendo una fuerza de alejamiento (pastoreo) cuando entra en su radio de acción.</p>

<hr>

<h2 id="tdd-technical-design-document">TDD (Technical Design Document)</h2>

<h3>1. Objetivos técnicos</h3>
<ul>
    <li>Desarrollar un sistema de Inteligencia Artificial de <em>Flocking</em> estable, que simule el comportamiento de hasta 80 ovejas sin impactar negativamente en el rendimiento.</li>
    <li>Integrar de forma robusta la IA con el sistema de navegación de Unity (NavMesh).</li>
    <li>Crear sistemas de datos modulares para gestionar la economía, el clima y los eventos emergentes.</li>
</ul>

<h3>2. Riesgos técnicos</h3>
<ul>
    <li><strong>Complejidad algorítmica:</strong> El cálculo de los Boids (centroide, radio) utiliza actualmente un bucle <em>O(n²)</em>. Funciona para un máximo de 80 ovejas, pero resulta crítico para escalabilidad.</li>
    <li><strong>Problemas de NavMesh:</strong> La proyección de destinos durante el estado de huida puede generar puntos fuera de la malla de navegación si los mapas están muy fragmentados.</li>
    <li><strong>Generación de Basura (GC):</strong> El uso de <code>RemoveAll</code> en ciclos de actualización (Update) genera picos de Garbage Collection que producen tirones (<em>stutters</em>).</li>
</ul>

<h3>3. Guías de estilo</h3>
<ul>
    <li>Convenciones estándar de C#.</li>
    <li>Variables privadas con prefijo <code>_</code> (ej. <code>_agentSpeed</code>).</li>
    <li>Modularidad: Separación clara entre los gestores globales (Managers) y el comportamiento individual de las entidades (Agents).</li>
</ul>

<h3>4. Librerías externas</h3>
<ul>
    <li>Se utilizará el sistema nativo de Unity <strong>NavMesh</strong> para el <em>pathfinding</em>.</li>
    <li>Para solucionar los problemas de complejidad algorítmica <em>O(n²)</em>, se evaluará la implementación de una solución de <strong>Spatial Hashing</strong> customizada o uso extensivo de <code>Physics.OverlapSphere NonAlloc</code>.</li>
</ul>

<h3>5. Organización de código (UML)</h3>
<p>La arquitectura de IA se fundamenta en dos bloques principales:</p>
<ul>
    <li><strong><code>FlockManager</code>:</strong> Cerebro colectivo. Almacena datos globales, calcula el centroide en cada frame y gestiona el instanciado de ovejas.</li>
    <li><strong><code>SheepAgent</code>:</strong> Lógica individual. Contiene su propia máquina de estados finitos (FSM) basada en 3 estados: <code>Grazing</code> (pastando), <code>Flocking</code> (en grupo) y <code>Fleeing</code> (huida).</li>
</ul>

<h3>6. Política de ramas (git)</h3>
<p>Se utilizará el modelo estándar de flujo de trabajo basado en ramas (Gitflow):</p>
<ul>
    <li><code>main</code>: Para versiones jugables y estables.</li>
    <li><code>develop</code>: Rama principal de integración técnica.</li>
    <li><code>feature/*</code>: Para desarrollos de nuevos sistemas (ej. <code>feature/weather-system</code>, <code>feature/wolf-ai</code>).</li>
</ul>

<h3>7. Presupuesto de performance</h3>
<ul>
    <li>Optimizar el bucle de actualización del rebaño para mantener un mínimo de 60 FPS.</li>
    <li>Reducir drásticamente la asignación de memoria en tiempo de ejecución sustituyendo llamadas a <code>RemoveAll</code> por notificaciones orientadas a eventos (por ejemplo, <code>OnDestroy</code> en <code>FoodSource</code>).</li>
</ul>

<h3>8. Método de entrega de builds</h3>
<p>Las builds se compilarán por hitos en un archivo ejecutable (ZIP) para Windows. Se incluirá soporte de depuración visual habilitable mediante comandos de consola para observar los centroides y fuerzas del rebaño.</p>

<h3>9. Versionado</h3>
<ul>
    <li><strong>Pre-producción (v0.1 - v0.3):</strong> Pruebas de <em>Flocking</em> puro y validación técnica del comportamiento de rebaño y NavMesh.</li>
    <li><strong>Producción (v0.4 - v0.8):</strong> Integración de recolección de economía, HUB y transición entre mapas.</li>
    <li><strong>Vertical Slice (v1.0):</strong> Bucle completo cerrado con el caserío, el pueblo, el viaje y el clima interactuando simultáneamente.</li>
</ul>

<h3>10. Plataforma y requisitos</h3>
<ul>
    <li><strong>Plataforma objetivo:</strong> PC (Windows).</li>
    <li>Soporte principal para teclado y ratón, evaluando la implementación de <em>gamepads</em> nativos en iteraciones futuras.</li>
</ul>

<h3>11. Elección de engine</h3>
<ul>
    <li><strong>Motor:</strong> Unity Engine.</li>
    <li><strong>Motivo:</strong> Excelente integración de matemáticas vectoriales necesarias para el sistema de Boids, robusto sistema NavMesh nativo y entorno ideal para la iteración rápida de scripts en C#.</li>
</ul>

<h3>12. Secciones específicas del proyecto (Sistema de Flocking)</h3>
<p>El elemento técnico central del proyecto es la simulación de rebaño (<em>Flocking</em>). El sistema funciona mediante la inyección de fuerzas en cascada:</p>
<ul>
    <li><strong>Sistema de Arousal:</strong> Variable emocional (0.0 a 1.0). Modula la velocidad de las ovejas y las transiciones de estado. Sube rápidamente al detectar amenazas y baja lentamente, generando una "memoria de miedo residual". Incluye mecánicas de contagio social entre vecinos cercanos.</li>
    <li><strong>Reglas Boids extendidas:</strong>
        <ul>
            <li><em>Separación, Alineación y Cohesión</em> clásicas.</li>
            <li><em>DensityStress:</em> Añade una fuerza de dispersión cuando la densidad local supera un umbral tolerado.</li>
            <li><em>Anti-Split:</em> Sistema magnético de seguridad para evitar que las ovejas se separen irreversiblemente del centroide cuando están en estado de pánico.</li>
            <li><em>Percepción Dinámica:</em> El rango de visión y detección de una oveja escala linealmente junto con su nivel de <em>arousal</em>.</li>
        </ul>
    </li>
    <li><strong>Alimentación y Prioridades:</strong> Cuando las ovejas no están amenazadas, utilizan un sistema en cascada para encontrar comida, priorizando focos activos antes de divagar aleatoriamente mediante un comportamiento de <em>Idle Wander</em> con desviaciones orgánicas.</li>
</ul>

<hr>

<h2 id="bibliografia-y-referencias">Bibliografía y referencias</h2>
<p>Se utilizarán referencias formales de la industria relativas al comportamiento de bandadas y rebaños (como el algoritmo clásico de Boids de Craig Reynolds) para sustentar la arquitectura técnica de la Inteligencia Artificial.</p>
