<h1>GDD (Game Design Document)</h1>

<h3>1. Overview</h3>
<p>En <em>Pastor del Caserío</em>, la supervivencia y el progreso van de la mano con el bienestar animal. El jugador debe preparar un carro, reunir a su rebaño y emprender viajes a través de caminos interconectados para llegar a fincas ricas en pastos. Durante el trayecto y la estancia, el rebaño está expuesto a depredadores y las inclemencias del tiempo. El éxito en la alimentación de las ovejas determina la cantidad y calidad de los productos generados (leche y lana), los cuales financian la restauración del caserío y la compra de nuevas herramientas.</p>

<h3>2. Project pillars</h3>
<ul>
    <li><strong>El rebaño como entidad viva:</strong> Las ovejas reaccionan de manera creíble gracias a un sistema emocional profundo. Se asustan, se contagian el pánico entre ellas y buscan refugio dinámicamente.</li>
    <li><strong>Gestión y Progresión tangible:</strong> Cada viaje cuenta. El esfuerzo económico se refleja en el caserío: reparar vallas amplía el número de ovejas permitidas, construir un cobertizo protege de eventos climáticos, y tener la caseta del perro desbloquea ayudas activas.</li>
    <li><strong>Aventura y Tensión:</strong> El viaje de ida y vuelta a las fincas es donde reside el riesgo. No se trata solo de llegar, sino de proteger al grupo y gestionar el tiempo antes del atardecer.</li>
</ul>

<h3>3. Project flow y Fases del Nivel</h3>
<p>El bucle central dicta el ritmo de juego. Al entrar al caserío, el tiempo avanza 12 horas. Desde allí, el jugador baja al pueblo, toma encargos y se dirige a la finca. Cada visita a una finca consta de:</p>
<ol>
    <li><strong>El viaje hasta la finca:</strong> Funciona como espacio de aventura. Ocurren encuentros, eventos meteorológicos y misiones.</li>
    <li><strong>La estancia en la finca:</strong> Fase de pastoreo activo. Las ovejas deben comer toda la hierba disponible para dar por completada la zona. Mientras pastan, el jugador puede explorar o completar retos secundarios.</li>
    <li><strong>La vuelta a casa:</strong> Especialmente importante en fincas lejanas. Obliga a gestionar el ciclo día/noche, incrementando la tensión si cae la noche en pleno camino.</li>
</ol>

<h3>4. Economía y Recursos</h3>
<ul>
    <li><strong>Barra Global de Felicidad:</strong> Afecta a todo el rebaño. Baja si el nivel de estrés es alto (por ataques de lobos o mal clima) o si la barra oculta de comida desciende.</li>
    <li><strong>La Lana:</strong> Se genera pasivamente cada cierto número de viajes. Su calidad y precio dependen directamente de la felicidad del rebaño. Es el recurso principal para dar grandes saltos de progreso y costear obras en el caserío.</li>
    <li><strong>La Leche:</strong> Se recolecta a diario tras cada viaje en el carro. Su cantidad depende del tiempo que el jugador haya logrado mantener a las ovejas pastando tranquilas. Sirve para comprar suministros, herramientas y objetos pequeños.</li>
</ul>

<h3>5. Sistemas Ambientales y Amenazas</h3>
<ul>
    <li><strong>El Clima:</strong> El viento no es meramente visual; aplica fuerzas físicas direccionales sobre el rebaño, alterando su trayectoria. La lluvia, por su parte, elimina la voluntad de pastar en zonas descubiertas, obligando al jugador a guiar al rebaño bajo árboles o salientes.</li>
    <li><strong>Depredadores (Lobos):</strong> No aparecen de forma aleatoria, sino mediante un sistema programado (triggers y temporizadores). Se aproximan desde los bordes del mapa con el objetivo de romper la formación, causar pánico (aumentando el <em>arousal</em> general) y cazar a las ovejas rezagadas.</li>
</ul>

<h3>6. Misiones y Coleccionables</h3>
<ul>
    <li><strong>Retos de NPC:</strong> Se recogen conversando en el pueblo. Aparecen en un tablón y son acciones concretas a realizar durante el viaje (ej. encontrar un objeto perdido en una ruta específica).</li>
    <li><strong>Coleccionables:</strong> Objetos dispersos por el entorno que incentivan la exploración más allá de la simple tarea de pastoreo. Al entregarlos, el jugador recibe recompensas y desbloqueables.</li>
</ul>

<h3>7. Arquetipos Visuales (Accesibilidad)</h3>
<p>Para evitar un HUD saturado, el estado del rebaño se comunica orgánicamente:</p>
<ul>
    <li><em>Rebaño en calma:</em> Ovejas muy dispersas, comportamiento individual de búsqueda de flores y pasto. Movimiento muy lento. Indica zona segura.</li>
    <li><em>Rebaño alerta:</em> Las ovejas detienen el pastoreo, se juntan activando la cohesión y aumentan su velocidad. Indica detección del jugador o de un peligro moderado.</li>
    <li><em>Huida en masa:</em> Velocidad máxima. Las ovejas se aglomeran impulsadas por el pánico extremo y la fuerza de anti-separación entra en juego. Peligro inmediato (lobo).</li>
    <li><em>Trauma residual:</em> Tras escapar, el nivel de miedo baja muy lentamente. Las ovejas se mantienen nerviosas y juntas antes de volver a dispersarse.</li>
</ul>