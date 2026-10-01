<h1>Wiki del Proyecto: Pastor del Caserío</h1>

<h2>Secciones Generales</h2>

<h3>1. Título y Descripción Breve</h3>
<p><strong>Título:</strong> Pastor del Caserío[cite: 96].</p>
<p><strong>Descripción:</strong> Videojuego de simulación, aventura y gestión en el que el jugador asume el rol de un pastor que debe hacer crecer su rebaño de ovejas y restaurar un viejo caserío. La aventura intercala la gestión de recursos con la supervivencia y protección del rebaño frente a peligros y adversidades climáticas en distintas fincas[cite: 96].</p>

<h3>2. Sobre el proyecto</h3>
<ul>
    <li><strong>Objetivos:</strong> Integrar mecánicas de gestión de recursos con un sistema profundo y orgánico de comportamiento de inteligencia artificial (IA) de rebaños (Flocking)[cite: 96, 102].</li>
    <li><strong>Scope:</strong> El desarrollo central se basa en la programación del comportamiento emergente del rebaño (Boids) y un bucle de juego claro. Se encuentra pendiente de decidir si la estructura global será un bucle cerrado (niveles lineales) para acotar el desarrollo, o un mundo abierto (Metroidvania) para mayor inmersión narrativa[cite: 96].</li>
</ul>

<hr>

<h1>GDD: Game Design Document</h1>

<h2>1. Overview</h2>
<p>El juego combina el cuidado y pastoreo del ganado con la recolección de recursos. El jugador comienza en un caserío apartado que sirve de base de operaciones y debe viajar a través de un pueblo central hacia diversas fincas. Durante el trayecto y la estancia, el rebaño está expuesto a depredadores, clima y estrés, factores que el jugador debe gestionar mediante posicionamiento y el uso de mejoras o gadgets[cite: 96, 97].</p>

<h2>2. Project pillars</h2>
<ul>
    <li><strong>Gestión y Progresión:</strong> La economía y la reparación del caserío dependen directamente del bienestar del rebaño (felicidad) y de la optimización del tiempo de pastoreo[cite: 98, 99].</li>
    <li><strong>Comportamiento Emergente:</strong> El rebaño no se controla directamente; reacciona de forma orgánica al entorno, al clima y a las amenazas a través de un sistema de contagio emocional y reglas de Flocking[cite: 102, 103].</li>
    <li><strong>Exploración y Riesgo:</strong> Los viajes hacia fincas más alejadas representan un peligro mayor, pero ofrecen mejores recursos y misiones secundarias[cite: 96, 98].</li>
</ul>

<h2>3. Project flow</h2>
<p>El bucle central del juego se divide en un ciclo claro de viaje y gestión[cite: 98]:</p>
<ol>
    <li><strong>Caserío (HUB):</strong> Pantalla de preparación, gestión de mejoras y avance temporal[cite: 97, 98].</li>
    <li><strong>Pueblo:</strong> Zona central (nodo) para comprar suministros, aceptar misiones (retos) y vender recursos[cite: 97, 98].</li>
    <li><strong>Viaje a la Finca:</strong> Trayecto a través de caminos que funcionan como espacio de aventura, donde ocurren eventos aleatorios y encuentros[cite: 98].</li>
    <li><strong>Estancia y Pastoreo:</strong> El rebaño debe consumir toda la hierba disponible mientras el jugador lo protege de depredadores y del clima[cite: 98].</li>
    <li><strong>Vuelta a casa (Fase en evaluación):</strong> Trayecto de regreso para asegurar los recursos obtenidos[cite: 98].</li>
</ol>

<h2>4. Features y sistemas</h2>

<h3>4.1 Economía y Recursos</h3>
<ul>
    <li><strong>Felicidad del Rebaño:</strong> Una barra global oculta afectada por la alimentación, el estrés (huida de lobos) y el clima. Determina la calidad de la lana generada[cite: 99].</li>
    <li><strong>Lana y Leche:</strong> La lana se genera pasivamente a lo largo de varios viajes y se utiliza para dar grandes saltos de progreso. La leche se recolecta a diario (dependiendo de la hierba consumida) y se usa para comprar herramientas menores[cite: 99].</li>
</ul>

<h3>4.2 Sistema de Misiones</h3>
<ul>
    <li><strong>Retos (Misiones de NPC):</strong> Se activan interactuando con los habitantes del pueblo (ej. Egoitz) y se completan durante la visita a los caminos y fincas[cite: 100].</li>
    <li><strong>Coleccionables:</strong> Objetos dispersos que incentivan la exploración. Se entregan automáticamente al NPC correspondiente a cambio de recompensas[cite: 100].</li>
</ul>

<h3>4.3 Sistema de Clima y Entorno</h3>
<ul>
    <li><strong>Viento y Lluvia:</strong> El clima es una mecánica activa. El viento empuja físicamente al rebaño, mientras que la lluvia las obliga a buscar zonas a cubierto, limitando las áreas de pasto disponibles[cite: 100]. Está pendiente de evaluación técnica si será fijo por nivel o dinámico[cite: 101].</li>
</ul>

<h2>5. Tutorialización + Accesibilidad</h2>
<p>Para facilitar la legibilidad sin necesidad de indicadores intrusivos en pantalla (HUD), la IA de las ovejas proyecta <strong>arquetipos de comportamiento visuales</strong> claramente distinguibles para el jugador[cite: 105]:</p>
<ul>
    <li><strong>Rebaño en calma:</strong> Ovejas dispersas pastando lentamente (zona segura)[cite: 105].</li>
    <li><strong>Rebaño alerta:</strong> Agrupamiento y aumento de velocidad por detección del jugador o peligro lejano[cite: 105].</li>
    <li><strong>Huida en masa:</strong> Velocidad máxima y cohesión de pánico ante un peligro inmediato[cite: 105].</li>
    <li><strong>Trauma residual:</strong> Agrupamiento nervioso mientras se relajan tras una huida[cite: 105].</li>
</ul>

<h2>6. Objetivos usuario</h2>
<ul>
    <li>El objetivo inmediato en cada nivel (Finca) es lograr que las ovejas coman toda la hierba disponible de forma segura[cite: 98].</li>
    <li>El objetivo a largo plazo es reinvertir los recursos generados para reparar el caserío (vallas, caseta del perro, cobertizo) y sostener a un rebaño cada vez mayor[cite: 96, 98].</li>
</ul>

<h2>7. Controles</h2>
<p><em>(Esta sección se retroalimentará con el diseño de control del pastor. Se recomienda implementar mecánicas activas relacionadas con un Perro Pastor para dotar al jugador de control táctico sobre la agrupación y detención de la IA del rebaño)</em>[cite: 107].</p>

<hr>

<h1>TDD: Technical Design Document</h1>

<h2>1. Objetivos técnicos</h2>
<ul>
    <li>Diseñar y programar un sistema robusto de IA colectiva (Flocking / Boids) capaz de gestionar las variables emocionales y físicas del rebaño de forma orgánica[cite: 102].</li>
    <li>Garantizar una navegación fluida en terrenos complejos mediante la correcta integración del NavMesh de Unity[cite: 105].</li>
</ul>

<h2>2. Riesgos técnicos</h2>
<ul>
    <li><strong>Rendimiento Crítico:</strong> El cálculo actual del centroide y fuerzas Boids tiene una complejidad de <em>O(n²)</em> evaluada en cada <em>frame</em>, lo que limita el número de entidades simultáneas[cite: 102, 106].</li>
    <li><strong>Atascos en NavMesh:</strong> Durante el estado de huida rápida, la proyección de destinos combinados puede enviar al agente fuera de los límites del NavMesh, atascando al rebaño en terrenos muy fragmentados[cite: 105].</li>
</ul>

<h2>3. Guías de estilo y Convenciones</h2>
<ul>
    <li><strong>Gestión de Estados:</strong> Las transiciones de la máquina de estados contarán con histéresis deliberada (añadiendo márgenes a los radios de detección) para evitar el <em>flickering</em> o parpadeo constante entre estados[cite: 102].</li>
    <li><strong>Registro Lazy:</strong> El sistema de alimentación (GrassCell) utilizará registros <em>lazy</em>; es decir, no se reservará una celda de pasto hasta que la oveja llegue físicamente a ella, para prevenir <em>deadlocks</em> lógicos[cite: 104].</li>
</ul>

<h2>4. Librerías externas</h2>
<p><em>(Actualmente el proyecto depende íntegramente de los paquetes base de físicas y navegación NavMesh proporcionados nativamente por el motor)</em>[cite: 105].</p>

<h2>5. Organización de código (Arquitectura)</h2>
<p>La IA está modularizada en dos responsabilidades claramente separadas[cite: 102]:</p>
<ul>
    <li><code>FlockManager</code>: Actúa como el cerebro colectivo. Gestiona datos globales, cálculo del centroide y el <em>spawn</em> general.</li>
    <li><code>SheepAgent</code>: Contiene la máquina de estados finitos (FSM) de cada oveja y la lógica de variables individuales continuas. Su FSM oscila entre <em>Grazing</em>, <em>Flocking</em> y <em>Fleeing</em>[cite: 102].</li>
</ul>

<h2>6. Política de ramas (git)</h2>
<p><em>(Sección genérica reservada para establecer políticas de Trunk-based development o GitFlow a medida que el equipo comience la producción de código).</em></p>

<h2>7. Presupuesto de performance</h2>
<p>Debido al problema algorítmico <em>O(n²)</em> en la función <code>CalculateBoids()</code>, el límite de rendimiento actual se sitúa en <strong>~80 ovejas simultáneas</strong>[cite: 102]. Para escalar a rebaños mayores, se estipula la necesidad técnica de implementar optimizaciones mediante <em>Spatial Hashing</em> o el uso de <code>Physics.OverlapSphere</code>[cite: 106].</p>

<h2>8. Método de entrega de builds</h2>
<p><em>(Sección reservada para documentar las <em>pipelines</em> de CI/CD aplicadas al proyecto Unity).</em></p>

<h2>9. Versionado</h2>
<p><em>(Versión actual del documento conceptual: 1.0. Las versiones de software se establecerán al alcanzar los hitos jugables mínimos).</em></p>

<h2>10. Plataforma y requisitos</h2>
<p>Las plataformas de destino se encuentran <strong>por definir</strong>. El rendimiento dependerá directamente de la optimización lograda sobre los cálculos de la IA del rebaño[cite: 96].</p>

<h2>11. Elección de engine</h2>
<p>Se ha elegido <strong>Unity (C#)</strong> debido a la robustez y facilidad de iteración que proporciona su sistema NavMesh integrado y el manejo de fuerzas físicas aplicadas a agentes autónomos[cite: 96, 105].</p>

<h2>12. Secciones específicas: Sistema de Comportamiento IA (Arousal & Flocking)</h2>
<ul>
    <li><strong>Arousal (Excitación):</strong> Variable continua que regula la emoción de la oveja. Sube rápidamente ante el peligro y desciende lentamente, simulando memoria de miedo. Además, se contagia socialmente entre ovejas cercanas[cite: 103].</li>
    <li><strong>Fuerzas Adicionales Boids:</strong> Al clásico Flocking (Separación, Alineación, Cohesión) se han sumado fuerzas customizadas como <em>DensityStress</em> (rechazo a la aglomeración cuando hay pánico) y <em>Anti-Split</em> (red de seguridad magnética que evita que las ovejas se separen definitivamente del centroide)[cite: 103, 104].</li>
    <li><strong>Sistema de Lobos:</strong> El comportamiento de los depredadores está diseñado para aproximarse desde los bordes del mapa. Su generación (<em>spawn</em>) no será aleatoria, sino estrictamente controlada mediante <em>triggers</em> narrativos y temporizadores programables[cite: 106].</li>
</ul>