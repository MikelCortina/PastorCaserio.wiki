<h1>GDD (Game Design Document)</h1>

<h3>1. Overview</h3>
<p>El jugador comienza con un pequeño rebaño y un caserío en ruinas[cite: 91]. El objetivo es guiar a las ovejas a través de caminos hacia fincas donde puedan pastar[cite: 91]. Tras alimentarlas, se recolectan recursos (lana y leche) que se venden en el pueblo para reparar el hogar y desbloquear mejoras[cite: 93, 94].</p>

<h3>2. Project pillars</h3>
<ul>
    <li><strong>El rebaño como entidad viva:</strong> Las ovejas reaccionan de manera creíble al entorno mediante un sistema emocional de <em>arousal</em>[cite: 98].</li>
    <li><strong>Progresión tangible:</strong> El esfuerzo se refleja en la restauración del caserío y la compra de estructuras como vallas o cobertizos[cite: 93, 94].</li>
    <li><strong>Tensión en el viaje:</strong> El camino hacia las fincas funciona como un espacio de aventura con peligros y eventos[cite: 93].</li>
</ul>

<h3>3. Project flow</h3>
<p>El bucle central consta de las siguientes etapas[cite: 93]:</p>
<ol>
    <li><strong>Caserío (HUB):</strong> Pantalla de gestión y descanso donde el tiempo avanza 12 horas[cite: 92].</li>
    <li><strong>Pueblo:</strong> Zona central para recoger misiones, comprar suministros y vender recursos[cite: 92, 96].</li>
    <li><strong>Camino y Finca (Nivel activo):</strong> 
        <ul>
            <li><em>Ida:</em> Atravesar caminos con eventos[cite: 93].</li>
            <li><em>Estancia:</em> Proteger a las ovejas hasta que consuman la hierba disponible[cite: 93].</li>
            <li><em>Vuelta:</em> Retorno al caserío (dependiendo de las rutas y el horario)[cite: 93, 96].</li>
        </ul>
    </li>
</ol>

<h3>4. Features y sistemas</h3>
<ul>
    <li><strong>Economía de Recursos:</strong>
        <ul>
            <li><em>Felicidad:</em> Métrica global afectada por la comida, el clima y el estrés. Determina la calidad de la lana y cantidad de leche[cite: 94].</li>
            <li><em>Lana:</em> Generada de forma pasiva, sirve para dar grandes saltos de progreso[cite: 94].</li>
            <li><em>Leche:</em> Recolectada a diario, sirve para comprar herramientas pequeñas[cite: 94].</li>
        </ul>
    </li>
    <li><strong>Mejoras del Caserío:</strong> Inversión en vallas, caseta del perro, cobertizos y huertos[cite: 93].</li>
    <li><strong>Sistema de Clima:</strong> El viento empuja físicamente al rebaño y la lluvia limita las zonas de pasto a espacios cubiertos[cite: 95].</li>
    <li><strong>Misiones:</strong> Tablón de retos de NPCs y entrega de coleccionables para fomentar la exploración[cite: 95].</li>
    <li><strong>Enemigos (Lobos):</strong> Entran desde los bordes del mapa buscando espantar y atrapar a las ovejas[cite: 101].</li>
</ul>

<h3>5. Tutorialización + Accesibilidad</h3>
<p>La legibilidad visual del rebaño transmite información vital al jugador[cite: 100]:</p>
<ul>
    <li><em>Rebaño en calma:</em> Ovejas dispersas pastando. (Zona segura)[cite: 100].</li>
    <li><em>Rebaño alerta:</em> Agrupación y aumento de velocidad. (Peligro detectado)[cite: 100].</li>
    <li><em>Huida en masa:</em> Velocidad máxima y cohesión de pánico. (Peligro inmediato)[cite: 100].</li>
</ul>