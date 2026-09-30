<h1>TDD (Technical Design Document)</h1>

<h3>1. Objetivos técnicos</h3>
<ul>
    <li>Desarrollar un sistema de Inteligencia Artificial de <em>Flocking</em> estable, que simule el comportamiento de hasta 80 ovejas[cite: 97].</li>
    <li>Integrar de forma robusta la IA con el sistema de navegación de Unity (NavMesh)[cite: 100].</li>
    <li>Crear sistemas de datos para gestionar el bucle de economía y tiempo[cite: 93, 94].</li>
</ul>

<h3>2. Riesgos técnicos</h3>
<ul>
    <li><strong>Complejidad algorítmica:</strong> El cálculo de los Boids utiliza actualmente un bucle <em>O(n²)</em>, lo cual es crítico para la escalabilidad a más de 80 ovejas[cite: 97, 101].</li>
    <li><strong>Problemas de NavMesh:</strong> La proyección de destinos durante el estado de huida puede generar puntos inaccesibles si los mapas están fragmentados[cite: 100].</li>
    <li><strong>Generación de Basura (GC):</strong> El uso de <code>RemoveAll</code> genera picos de Garbage Collection; se debe reemplazar por notificaciones basadas en eventos[cite: 101].</li>
</ul>

<h3>3. Organización de código (UML)</h3>
<p>La arquitectura de IA se fundamenta en dos bloques principales[cite: 97]:</p>
<ul>
    <li><strong><code>FlockManager</code>:</strong> Cerebro colectivo. Almacena datos globales y calcula el centroide en cada frame[cite: 97].</li>
    <li><strong><code>SheepAgent</code>:</strong> Lógica individual. Contiene su propia FSM basada en los estados: <code>Grazing</code>, <code>Flocking</code> y <code>Fleeing</code>[cite: 97].</li>
</ul>

<h3>4. Secciones específicas del proyecto (Sistema de Flocking)</h3>
<p>El elemento técnico central es la simulación de rebaño, inyectando fuerzas matemáticas[cite: 98, 99]:</p>
<ul>
    <li><strong>Sistema de Arousal:</strong> Variable emocional que modula velocidad y comportamiento. Sube rápidamente ante amenazas y cuenta con contagio social[cite: 98].</li>
    <li><strong>Reglas Boids extendidas:</strong>
        <ul>
            <li><em>Separación, Alineación y Cohesión</em>[cite: 98].</li>
            <li><em>DensityStress:</em> Añade fuerza de dispersión al superar la densidad tolerada[cite: 98].</li>
            <li><em>Anti-Split:</em> Red de seguridad magnética contra separaciones permanentes del grupo en momentos de pánico[cite: 99].</li>
            <li><em>Fuerza de Viento y Atracción a comida:</em> Influencias externas en el cálculo direccional[cite: 99].</li>
        </ul>
    </li>
    <li><strong>Alimentación (Idle Wander):</strong> Sistema de prioridades en cascada para encontrar hierba o dispersarse libremente con desviaciones orgánicas[cite: 99].</li>
</ul>

<h3>5. Decisiones de Arquitectura Pendientes</h3>
<ul>
    <li>Optimizaciones de <em>Spatial Hashing</em> para solucionar la complejidad <em>O(n²)</em>[cite: 101].</li>
    <li>Definir e implementar lógicas del viento directas al sistema de fuerzas de Boids[cite: 102].</li>
</ul>