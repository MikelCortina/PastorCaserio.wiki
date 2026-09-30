<h1>TDD (Technical Design Document)</h1>

<h3>1. Arquitectura de Inteligencia Artificial (El Rebaño)</h3>
<p>El núcleo técnico del juego es la simulación de comportamiento colectivo integrado con <code>NavMesh</code>. Se divide en dos clases maestras:</p>
<ul>
    <li><strong><code>FlockManager</code>:</strong> El cerebro del sistema. Gestiona el instanciado de ovejas, mantiene los datos globales y calcula el centroide del grupo en cada <em>frame</em> para establecer el punto de gravedad.</li>
    <li><strong><code>SheepAgent</code>:</strong> Lógica operada a nivel de individuo. Controla la navegación particular, el cálculo de fuerzas locales y la máquina de estados finitos (FSM).</li>
</ul>

<h3>2. Máquina de Estados (FSM) y Sistema de Arousal</h3>
<p>Cada <code>SheepAgent</code> opera bajo tres estados base: <code>Grazing</code> (Pastando), <code>Flocking</code> (En rebaño) y <code>Fleeing</code> (Huyendo). Las transiciones tienen histéresis deliberada (añadiendo márgenes a los radios de detección) para evitar un <em>flickering</em> de estados cuando las variables fluctúan rápido.</p>
<p>El <strong>Arousal</strong> es la métrica emocional central (0.0 a 1.0):</p>
<ul>
    <li><strong>Subida y Bajada:</strong> Tiene una subida vertiginosa (reacción inmediata al miedo) pero una caída muy lenta (memoria de trauma residual), lo que evita que el rebaño se calme inmediatamente después de que un lobo desaparece.</li>
    <li><strong>Contagio Social:</strong> Si una oveja calmada está cerca de una oveja en pánico, absorbe su miedo, creando oleadas emergentes de terror en el rebaño sin necesidad de un controlador central que lo orqueste.</li>
</ul>

<h3>3. Algoritmo Boids Extendido</h3>
<p>El sistema <code>CalculateBoids()</code> extiende las tres reglas clásicas de Craig Reynolds sumando variables dinámicas basadas en el estado emocional:</p>
<ul>
    <li><strong>Separación:</strong> Fuerza normalizada e inversamente proporcional a la distancia.</li>
    <li><strong>Alineación:</strong> Promediada y multiplicada por el nivel de <em>Arousal</em>. Si una oveja entra en pánico, arrastra la dirección general de sus vecinas.</li>
    <li><strong>Cohesión:</strong> Se desactiva durante el estado de pastoreo para permitir dispersión natural, y se magnifica durante el pánico.</li>
    <li><strong>DensityStress:</strong> Cuando la aglomeración supera un umbral, se aplica una fuerza repulsiva desde el centro. En estado de pánico, las ovejas toleran menos la densidad y se empujan más fuerte.</li>
    <li><strong>Radio Dinámico:</strong> El radio de percepción visual (<code>Lerp</code>) crece cuando las ovejas se asustan, amplificando la velocidad de propagación del miedo.</li>
</ul>

<h3>4. Capas de Fuerza Auxiliares</h3>
<ul>
    <li><strong>Gravedad (Flock Gravity):</strong> Una atracción suave hacia el centroide para ovejas rezagadas. En estado de pánico, el multiplicador se dispara para aglutinar al rebaño de golpe.</li>
    <li><strong>Anti-Split:</strong> Sistema de magnetismo de emergencia. Si una oveja supera un radio máximo de separación bajo alto <em>Arousal</em>, sufre una fuerza de retorno forzosa gradual para evitar que el rebaño se divida en grupos huérfanos.</li>
    <li><strong>Jerarquía de Alimentación (Idle Wander):</strong> Rutina en cascada. El agente busca: 1º Focos de comida activos, 2º Zonas de pasto general, 3º Búsqueda de nuevas celdas, 4º Divagación aleatoria. Este sistema utiliza un registro "lazy" para evitar que múltiples ovejas reserven el mismo spot de hierba generando bloqueos lógicos.</li>
</ul>

<h3>5. Riesgos Técnicos y Backlog de Mejoras</h3>
<ul>
    <li><strong>Cuello de botella O(n²):</strong> El cálculo de distancias entre entidades revisa toda la lista. Se vuelve crítico si se superan las 80 ovejas. <em>Solución propuesta:</em> Migrar el sistema a <em>Spatial Hashing</em> o utilizar <code>Physics.OverlapSphere NonAlloc</code> con una máscara de capas dedicada.</li>
    <li><strong>Garbage Collection Stutters:</strong> Llamadas estructurales como <code>RemoveAll</code> dentro del bucle <code>Update()</code> generan caídas de <em>frames</em>. <em>Solución propuesta:</em> Refactorizar hacia un modelo orientado a eventos (listeners en <code>OnDestroy</code>).</li>
    <li><strong>Proyección de NavMesh:</strong> Multiplicar el vector de huida puede mandar el punto de destino fuera del mapa jugable en áreas fragmentadas. Requiere validación y muestreo de radio seguro en <code>NavMesh.SamplePosition()</code>.</li>
    <li><strong>Integración del Viento:</strong> Aún pendiente. Se requiere que las ráfagas climáticas apliquen un vector de fuerza persistente sobre el sumatorio de <code>CalculateBoids()</code>, desviando orgánicamente la dirección de pastoreo.</li>
</ul>