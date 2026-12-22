# Modern Art Gallery

He maquetado una web de dos páginas con HTML y CSS. La portada presenta las salas de la galería y la página de ubicación reúne el mapa, la dirección y el horario de visita.

![Portada de escritorio con el título superpuesto a la fotografía de dos visitantes y el botón Our Location a la derecha](docs/portada.jpg)

## Cómo ver el proyecto

Descarga o clona el repositorio y abre [index.html](index.html) en el navegador. He guardado las imágenes y las fuentes en el proyecto, así que puedes recorrer las dos páginas sin conexión y sin instalar dependencias.

Pulsa **Our Location** para ir a [location.html](location.html) y **Back to Home** para volver a la portada. También puedes recorrer los enlaces con **Tab** y abrirlos con **Enter**.

## Del móvil al escritorio

Tomé como referencia las seis vistas del PDF del ejercicio. Empecé por la versión móvil y añadí dos consultas de medios en [style.css](css/style.css) para adaptar la distribución a pantallas más anchas.

| Portada en móvil · 375 px | Ubicación en tablet · 768 px |
|:---:|:---:|
| <img src="docs/portada-movil.jpg" width="250" alt="Fotografía de la galería seguida del título, la presentación y el enlace de ubicación"> | <img src="docs/ubicacion-tablet.jpg" width="282" alt="Mapa de Newport sobre la dirección en dos columnas y el pie de página terracota"> |

- **Móvil.** Ordené las fotografías y los textos en una columna siguiendo el orden de lectura del HTML.
- **Tablet, desde 768 px.** Usé las áreas de CSS Grid para colocar la foto del banco a la izquierda y apilar a su derecha la foto del pasillo y el bloque «Come & Be Inspired». En la página de ubicación separé el título y los datos de visita en dos columnas.
- **Escritorio, desde 1200 px.** Dividí la cabecera en columnas para superponer el título y la presentación a los dos extremos de la fotografía. Centré la galería y el contenido del pie en un ancho de 1110 px.

## Cómo resolví el mapa y la navegación

Usé `<picture>` para elegir entre tres encuadres del mapa. Coloqué la imagen, el marcador y el enlace de regreso en la misma celda de Grid. Así pude centrar el marcador y alinear el botón arriba a la izquierda sin desplazar la imagen.

Reutilicé el mismo estilo de botón en las dos páginas y cambié de lado la flecha para indicar el regreso. Al pasar el ratón por el botón o seleccionarlo con el teclado, el fondo del texto pasa de negro a terracota y el de la flecha cambia de terracota a negro.

El mapa es una imagen estática. Los iconos del pie enlazan a las páginas de inicio de las redes sociales porque el diseño no incluye perfiles propios de la galería.

## Recursos

Guardé las fotografías en JPG, los mapas en WebP y los logotipos, las flechas y los iconos en SVG. Las dos fuentes se cargan localmente en formato WOFF2 e incluyen sus licencias SIL Open Font License.

- [Big Shoulders Display · peso 900](assets/fonts/OFL-big-shoulders-display.txt) para los títulos y botones.
- [Outfit · peso 300](assets/fonts/OFL-outfit.txt) para los textos.
