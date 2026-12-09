1. Descripcion

Título del proyecto: Valhalla-landing-Lauren-Taborda

Nombre completo:Lauren Manuela Taborda Bedoya

Clan: Ubuntu

Cohorte: 8

2. Enlaces 
Repositorio: https://github.com/laurentrabajosocial-code/Valhalla-landing-Lauren-Taborda.git
Sitio publicado:https://laurentrabajosocial-code.github.io/Valhalla-landing-Lauren-Taborda/

3. Capturas en móvil (375 px) y escritorio (1440 px), y captura del validador W3C.

4. Decisiones técnicas

Durante el desarrollo se tomaron decisiones orientadas a mantener un código organizado, comprensible y accesible segun las indicaciones de la prueba en los objetivos especificos.

Decisión 1. Utilización de HTML5 semántico

Se utilizaron etiquetas como header, nav, main, section, article y footer para organizar el contenido según su función.

Esta decisión permite construir una estructura más comprensible para los navegadores, las tecnologías de asistencia y los desarrolladores que necesiten revisar o modificar el código.

También se estableció una jerarquía de encabezados, utilizando h1 para el título principal y encabezados secundarios para organizar las diferentes secciones.

Adicionalmente, se utilizó un contenedor general mediante div con la clase kx-shell-07, cumpliendo el requisito técnico de la prueba.

Decisión 2. Utilización de CSS Grid y Flexbox

Se utilizaron ambas herramientas de distribución porque cumplen funciones diferentes dentro del diseño.

CSS Grid: se implementó en las secciones que necesitan organizar contenido en columnas, como Nosotros, Servicios, Preguntas frecuentes y Testimonios.

Por ejemplo, en Nosotros se utiliza una distribución de dos columnas en pantallas grandes para ubicar el texto y la imagen. En dispositivos pequeños se utiliza una sola columna.

Flexbox: se utiliza para organizar elementos en una misma dirección, como el logotipo y la navegación, los iconos y textos de los servicios, los formularios y los enlaces del pie de página.

La combinación de estas herramientas permite adaptar la distribución sin recurrir a posicionamientos rígidos.

Decisión 3. Navegación interna sin JavaScript

Debido a que el proyecto tiene como requisito no utilizar JavaScript, la navegación se construyó mediante enlaces HTML y atributos id.

Por ejemplo:

<a href="#about">Nosotros</a>

<section id="about">
    ...
</section>

Cuando el visitante selecciona el enlace Nosotros, el navegador identifica el elemento que contiene id="about" y se desplaza directamente hasta esa sección.

Para las preguntas frecuentes se utilizaron las etiquetas details y summary, que permiten desplegar y contraer respuestas mediante funcionalidades nativas de HTML.

En los testimonios se implementaron indicadores circulares que enlazan directamente con cada tarjeta mediante identificadores individuales.

De esta manera se resolvió la navegación y la interacción básica sin incorporar código JavaScript.

7. Diseño responsive

El proyecto sigue un enfoque mobile-first, comenzando por la organización de los elementos para pantallas pequeñas y ampliando posteriormente la distribución para tabletas y computadores.

Se utilizaron:

Media Queries para modificar los estilos según el ancho de pantalla.

Flexbox para reorganizar los componentes.

CSS Grid para adaptar las columnas.

clamp() para controlar tamaños de texto fluidos.

Porcentajes y anchos máximos para evitar dimensiones rígidas.

Imágenes adaptables mediante max-width: 100%.

Se establecieron puntos de adaptación en 600 px, 900 px y 1440 px.

El objetivo es garantizar una experiencia de navegación clara en dispositivos desde 320 px de ancho hasta pantallas de escritorio de mayor tamaño.

8. Accesibilidad

Se tuvieron en cuenta diferentes prácticas para mejorar la accesibilidad:

Uso de etiquetas HTML semánticas.

Inclusión del atributo lang="es" para identificar el idioma.

Etiquetas asociadas a los campos de los formularios.

Textos alternativos en las imágenes mediante alt.

Navegación mediante enlaces internos.

Estados visuales de enfoque mediante :focus-visible.

Contraste entre el fondo oscuro y los textos claros.

Identificación de las zonas de navegación mediante aria-label.

También se incorporó el atributo data-build="r1107" en la etiqueta body, según el requisito establecido.

9. Uso de inteligencia artificial

¿Se utilizó inteligencia artificial? Sí.

Se utilizó ChatGPT como herramienta de apoyo durante el proceso de aprendizaje y desarrollo del proyecto.

Su participación se enfocó en:

Comprender la estructura y el funcionamiento de las etiquetas HTML.

Recibir explicaciones sobre propiedades CSS, variables, Flexbox y Grid.

Orientar la construcción del diseño responsive.

Resolver dudas sobre la organización del código.

Apoyar la elaboración de la documentación técnica.

La inteligencia artificial se utilizó como asistente de consulta y aprendizaje, no como sustituto de la comprensión del código.

Las propuestas recibidas fueron revisadas y adaptadas durante el desarrollo.

Los prompts y las actividades en las que se utilizó esta herramienta se encuentran documentados en el archivo PROMPTS.md.

10. Retos encontrados y soluciones

Durante el desarrollo se identificaron diferentes retos técnicos y de aprendizaje:

Reto 1. Comprender la organización semántica del HTML

Dificultad: inicialmente era necesario comprender por qué no todos los elementos debían construirse utilizando div.

Solución: se identificaron las funciones de las etiquetas semánticas y se utilizaron según el significado del contenido. Los elementos div se reservaron para agrupaciones que necesitan un contenedor sin significado semántico específico.

Reto 2. Reproducir el diseño de referencia

Dificultad: conseguir una apariencia visual similar a la referencia utilizando únicamente CSS propio.

Solución: se definieron variables CSS para centralizar colores, tipografía y dimensiones. Posteriormente se utilizaron propiedades de distribución, espaciado, bordes y degradados para construir la identidad visual.

Reto 3. Adaptar el contenido a diferentes pantallas

Dificultad: una distribución adecuada para computadores no necesariamente funciona en celulares, donde el espacio horizontal es limitado.

Solución: se implementó un enfoque mobile-first, utilizando Grid, Flexbox y Media Queries para reorganizar las secciones según el ancho disponible.

Reto 4. Implementar interacciones sin JavaScript

Dificultad: algunos elementos de la referencia requerían comportamientos interactivos, pero el proyecto no permite JavaScript.

Solución: se utilizaron enlaces ancla para la navegación, elementos details y summary para las preguntas frecuentes e indicadores enlazados a los testimonios.