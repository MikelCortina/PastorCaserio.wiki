<h1>Wiki del Proyecto: Pastor del Caserío</h1>

<h2>Secciones Generales</h2>

<h3>1. Título y Descripción Breve</h3>
<p><strong>Título:</strong> Pastor del Caserío[cite: 96].</p>
<p><strong>Descripción:</strong> Videojuego de aventura y gestión donde juegas como un pastor que debe hacer crecer su rebaño de ovejas y arreglar un viejo caserío[cite: 96]. El juego mezcla la gestión de tus recursos con la necesidad de proteger a los animales frente a peligros y adversidades del clima en diferentes zonas[cite: 96].</p>

<h3>2. Sobre el proyecto</h3>
<ul>
    <li><strong>Objetivos:</strong> Unir mecánicas clásicas de gestión de recursos con un sistema de inteligencia artificial muy cuidado, donde las ovejas se comporten y muevan juntas de manera natural, como un rebaño real[cite: 96, 102].</li>
    <li><strong>Alcance (Scope):</strong> El desarrollo principal se centra en programar cómo actúan las ovejas en grupo y en tener un ciclo de juego muy claro[cite: 96]. Está pendiente decidir si el mapa será un mundo abierto (para dar más libertad de exploración) o si estará dividido en niveles separados (para que el desarrollo sea más fácil y rápido)[cite: 96].</li>
</ul>

<hr>

<h1>GDD: Documento de Diseño del Juego</h1>

<h2>1. Resumen General (Overview)</h2>
<p>El juego combina el pastoreo de animales con la recolección de recursos[cite: 96]. Empiezas en un caserío que sirve como tu base de operaciones segura[cite: 97]. Desde allí, viajas a través del pueblo hacia distintos campos de pasto[cite: 97]. Durante el viaje y mientras las ovejas comen, debes protegerlas de los lobos, del clima y evitar que se estresen, usando herramientas y colocando bien a tu personaje[cite: 96, 97].</p>

<h2>2. Pilares del Proyecto</h2>
<ul>
    <li><strong>Gestión y Progreso:</strong> El dinero y los materiales para arreglar tu caserío dependen directamente de lo felices que estén tus ovejas y de aprovechar al máximo el tiempo que pasan comiendo[cite: 98, 99].</li>
    <li><strong>Comportamiento Natural:</strong> No controlas a las ovejas con un mando[cite: 102]. Ellas actúan por su cuenta según lo que pase a su alrededor: buscan comida, huyen de las amenazas y se contagian el miedo entre ellas[cite: 102, 103].</li>
    <li><strong>Exploración y Riesgo:</strong> Llevar a las ovejas a los prados más lejanos es más peligroso, pero allí encontrarás mejores recursos y misiones secundarias[cite: 96, 98].</li>
</ul>

<h2>3. Ciclo de Juego (Project Flow)</h2>
<p>El juego se divide en una rutina muy clara que repetirás constantemente[cite: 98]:</p>
<ol>
    <li><strong>Caserío (Tu base):</strong> Es la pantalla donde te preparas, compras mejoras para la granja y dejas que pase el tiempo[cite: 97, 98].</li>
    <li><strong>Pueblo:</strong> Una zona intermedia para comprar objetos, aceptar misiones de los vecinos y vender tu lana o leche[cite: 97, 98].</li>
    <li><strong>Viaje al prado:</strong> El camino hacia los pastos es una aventura en sí misma donde pueden ocurrir eventos sorpresa[cite: 98].</li>
    <li><strong>Pastoreo:</strong> Las ovejas deben comerse toda la hierba disponible mientras tú vigilas que no les pase nada[cite: 98].</li>
    <li><strong>Vuelta a casa (Por decidir):</strong> Se está evaluando si añadir el viaje de regreso como parte del reto para asegurar lo que has conseguido[cite: 98].</li>
</ol>

<h2>4. Características y Sistemas</h2>

<h3>4.1 Economía y Recursos</h3>
<ul>
    <li><strong>Felicidad del Rebaño:</strong> Hay un medidor oculto de felicidad que baja si las ovejas pasan hambre, se asustan huyendo de los lobos o sufren mal tiempo[cite: 99]. Si son felices, darán mejor lana[cite: 99].</li>
    <li><strong>Lana y Leche:</strong> La lana tarda varios viajes en crecer y sirve para conseguir mucho dinero de golpe[cite: 99]. La leche se recoge a diario (dependiendo de cuánta hierba hayan comido) y sirve para comprar herramientas pequeñas o para el día a día[cite: 99].</li>
</ul>

<h3>4.2 Sistema de Misiones</h3>
<ul>
    <li><strong>Retos de los vecinos:</strong> Son tareas que te piden los habitantes del pueblo (como Egoitz) y que debes cumplir mientras estás fuera cuidando a las ovejas[cite: 100].</li>
    <li><strong>Coleccionables:</strong> Objetos escondidos por el mapa que te animan a explorar[cite: 100]. Si los encuentras, puedes dárselos a ciertos personajes a cambio de un premio[cite: 100].</li>
</ul>

<h3>4.3 Sistema de Clima</h3>
<ul>
    <li><strong>Viento y Lluvia:</strong> El clima afecta directamente a la partida. El viento empuja físicamente a las ovejas en la dirección en la que sopla[cite: 100]. La lluvia hace que las ovejas busquen zonas techadas, impidiendo que coman en ciertas partes del prado[cite: 100]. Falta decidir si el clima será fijo en cada nivel o si cambiará por sorpresa[cite: 101].</li>
</ul>

<h2>5. Aprendizaje visual (Accesibilidad)</h2>
<p>Para no llenar la pantalla de textos y barras de energía, las ovejas actuarán de una forma muy visual para que sepas qué les pasa con solo mirarlas[cite: 105]:</p>
<ul>
    <li><strong>Tranquilas:</strong> Comen separadas unas de otras y caminan despacio. Significa que la zona es segura[cite: 105].</li>
    <li><strong>Alerta:</strong> Se agrupan y caminan un poco más rápido si sienten que hay algo extraño cerca[cite: 105].</li>
    <li><strong>Pánico:</strong> Corren a toda velocidad y se pegan mucho unas a otras para huir de un peligro inminente[cite: 105].</li>
    <li><strong>Nerviosas:</strong> Se quedan muy juntas y alteradas después de un susto, hasta que se calman poco a poco[cite: 105].</li>
</ul>

<h2>6. Objetivos del Jugador</h2>
<ul>
    <li><strong>A corto plazo:</strong> En cada viaje, tu objetivo es lograr que las ovejas coman toda la hierba disponible sin que los lobos se las coman a ellas[cite: 98].</li>
    <li><strong>A largo plazo:</strong> Usar el dinero ganado para arreglar el caserío (construir vallas nuevas, un cobertizo, una caseta para el perro) y poder mantener a un rebaño cada vez más grande[cite: 96, 98].</li>
</ul>

<h2>7. Controles</h2>
<p><em>(Esta sección se completará cuando diseñemos exactamente qué botones usará el pastor. Se recomienda añadir la opción de tener un Perro Pastor para que el jugador pueda darle órdenes sencillas a las ovejas, como agruparse o detenerse)</em>[cite: 107].</p>

<hr>

<h1>TDD: Documento de Diseño Técnico</h1>
<p><em>(Esta sección explica cómo se va a construir el juego por dentro).</em></p>

<h2>1. Objetivos Técnicos</h2>
<ul>
    <li>Crear un sistema de Inteligencia Artificial (IA) donde las ovejas se muevan juntas de forma creíble, reaccionando a las emociones y a los obstáculos de forma natural[cite: 102].</li>
    <li>Asegurar que las ovejas sepan moverse por el mapa sin chocarse contra los árboles o quedarse atascadas en las paredes[cite: 105].</li>
</ul>

<h2>2. Riesgos Técnicos</h2>
<ul>
    <li><strong>Problemas de Rendimiento:</strong> El sistema de las ovejas hace cálculos matemáticos muy pesados para saber a qué distancia están unas de otras[cite: 102]. Si hay demasiadas ovejas, el juego podría ir lento[cite: 106].</li>
    <li><strong>Atascos en el mapa:</strong> Cuando las ovejas huyen muy rápido, el sistema podría calcular mal la ruta de escape y hacer que se queden atrapadas en zonas estrechas del escenario[cite: 105].</li>
</ul>

<h2>3. Reglas de Programación</h2>
<ul>
    <li><strong>Márgenes de decisión:</strong> Las ovejas tendrán un margen de tolerancia antes de cambiar de acción. Esto evita que parezca que están "parpadeando" o dudando todo el rato entre huir y comer[cite: 102].</li>
    <li><strong>Reserva de comida en el último momento:</strong> Para evitar que dos ovejas se bloqueen intentando comer del mismo sitio de hierba, no se "reservarán" el sitio hasta que lleguen físicamente a él[cite: 104].</li>
</ul>

<h2>4. Herramientas Externas</h2>
<p><em>(Actualmente el proyecto solo utiliza las herramientas de movimiento y físicas que vienen incluidas de fábrica en el motor del juego)</em>[cite: 105].</p>

<h2>5. Organización de la Inteligencia Artificial</h2>
<p>La mente del rebaño está dividida en dos partes separadas para que el código sea limpio[cite: 102]:</p>
<ul>
    <li><strong>El Cerebro del Grupo (FlockManager):</strong> Se encarga de saber hacia dónde va el grupo en general y hace aparecer a las ovejas en el mapa[cite: 102].</li>
    <li><strong>El Cerebro Individual (SheepAgent):</strong> Controla a cada oveja por separado. Decide si esa oveja en concreto debe pastar, seguir al resto o salir huyendo[cite: 102].</li>
</ul>

<h2>6. Política de Trabajo en Equipo (Ramas y Git)</h2>
<p><em>(Aquí se definirán las normas sobre cómo los programadores subirán sus cambios al proyecto común sin borrar el trabajo de los demás).</em></p>

<h2>7. Límites de Rendimiento (Presupuesto)</h2>
<p>Por culpa de los cálculos matemáticos del rebaño, ahora mismo el juego solo soporta <strong>unas 80 ovejas a la vez</strong> de forma fluida[cite: 102]. Para tener rebaños más grandes, habrá que programar técnicas avanzadas que dividan el mapa en cuadrículas invisibles para aligerar la carga del procesador[cite: 106].</p>

<h2>8. Entrega de Versiones</h2>
<p><em>(Aquí se explicará cómo se generarán versiones jugables automáticas para que los </em>testers<em> puedan probar el juego regularmente).</em></p>

<h2>9. Versionado</h2>
<p><em>(Este documento es la versión 1.0. Los números de versión del juego irán avanzando según vayamos teniendo cosas que se puedan jugar de verdad).</em></p>

<h2>10. Plataforma y Requisitos</h2>
<p>Todavía <strong>no se ha decidido</strong> en qué consolas o aparatos (PC, Switch, móviles) saldrá el juego[cite: 96]. Dependerá de cuánto logremos optimizar la inteligencia de las ovejas para que el juego no se quede pillado en aparatos menos potentes[cite: 96].</p>

<h2>11. Elección del Motor de Juego</h2>
<p>Se ha elegido <strong>Unity</strong> porque tiene herramientas integradas muy buenas para que los personajes esquiven obstáculos por el mapa y porque maneja muy bien las fuerzas físicas que necesitamos para los empujones entre ovejas[cite: 96, 105].</p>

<h2>12. Detalles Especiales: Cómo funciona la mente de las ovejas</h2>
<ul>
    <li><strong>Nivel de Nerviosismo:</strong> Cada oveja tiene un medidor interno de miedo. Sube muy rápido si hay peligro, pero baja despacio (como si se quedaran asustadas un rato)[cite: 103]. Además, si una oveja se asusta, contagia el miedo a las que tiene cerca[cite: 103].</li>
    <li><strong>Reglas de movimiento de grupo:</strong> Aparte de las típicas reglas de seguirse y mantener las distancias, hemos añadido una regla de <em>Agobio</em> (se alejan más entre ellas si están muy asustadas y apretadas) y una de <em>Imán</em> (para evitar que una oveja se pierda y se separe para siempre del rebaño)[cite: 103, 104].</li>
    <li><strong>Aparición de los Lobos:</strong> Los lobos no aparecerán al azar. Saldrán desde los bordes del mapa en momentos muy concretos diseñados por nosotros, para crear tensión exactamente cuando queremos que ocurra[cite: 106].</li>
</ul>