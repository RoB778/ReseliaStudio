# Reselia Studio: web de la agencia

## Archivos

- `index.html`: la web completa, en un solo archivo (HTML + CSS + JS).
- `gracias.html`: página a la que llega el cliente después de enviar el formulario.
- `aviso-legal.html`, `privacidad.html`, `cookies.html`: textos legales base.
- `img/`: capturas de los conceptos de diseño en WebP (varios tamaños) y `og.jpg` para compartir en redes.
- `fonts/`: Geist e Instrument Serif alojadas en la propia web.
- `robots.txt`, `sitemap.xml`, `favicon.svg`.

## Subir a Netlify

Arrastra la carpeta entera a Netlify (Sites › Add new site › Deploy manually). No hace falta compilar nada.

El formulario ya está preparado para **Netlify Forms** (`name="demo-gratis"`, `data-netlify="true"`, campo oculto `form-name` y antispam `bot-field`). Tras el primer despliegue, los envíos aparecen en Netlify › Forms › demo-gratis. Desde ahí puedes activar un aviso por correo para cada lead nuevo.

## Antes de publicar

1. **Dominio**: sustituir `https://www.TU-DOMINIO.es/` en `index.html` (canonical, Open Graph, JSON-LD), `robots.txt` y `sitemap.xml`.
2. **Textos legales**: completar titular, NIF, dirección y correo en las tres páginas legales, y que los revise tu gestoría. Si activas avisos de Netlify Forms, menciona a Netlify como proveedor en la política de privacidad.
3. **Cookies**: la web no usa cookies. Carga GSAP, ScrollTrigger y Lenis desde jsDelivr (un CDN público sin cookies); si prefieres no depender de terceros, descarga esos tres archivos a una carpeta `js/` y cambia las tres rutas al final de `index.html`.

## WhatsApp

Todos los botones apuntan al 722 180 111 con este mensaje predefinido: «Hola, vengo de vuestra web. Tengo un negocio de [tipo de negocio] en [localidad] y me gustaría ver la demo gratis de mi web.»

## Animaciones y efectos

- **Pantalla de carga**: contador del 0 al 100 y cortinilla que sube. Solo sale la primera vez en cada sesión; al recargar, entra directa.
- **Portada en WebGL**: fondo de «seda líquida» en los colores de la marca, que se deforma al mover el ratón. Se dibuja a resolución reducida y se pausa cuando sale de pantalla o la pestaña no está activa. Sin WebGL, se ve un degradado fijo.
- **Cómo funciona en tarjetas apiladas**: los tres pasos se superponen al hacer scroll (la anterior se aleja un poco), cada uno con su escena: chat de WhatsApp, lista de cambios y resultado en Google.
- **Carrusel lateral de conceptos**: en ordenador la sección se fija y las tarjetas avanzan en horizontal al hacer scroll, con barra de progreso e inclinación según la velocidad. En móvil y tableta es un carrusel que se desliza con el dedo, con imán en cada tarjeta.
- **Distorsión líquida** al pasar el ratón por las imágenes de los trabajos (ondas y separación de color), solo en dispositivos con ratón.
- **Cursor propio**: punto y anillo; crece sobre enlaces y se convierte en «Ver demo» sobre los trabajos. En móvil no se activa.
- **Menú con texto barajado** al pasar el ratón, botones magnéticos y tarjetas con brillo que sigue al ratón.
- **Transición entre páginas**: cortinilla azul al ir a las páginas legales.
- Scroll suave con Lenis, titulares palabra a palabra y bloques escalonados con GSAP + ScrollTrigger.
- **Accesibilidad**: si el usuario pide reducir movimiento, no hay pantalla de carga, cursor animado ni animaciones (la portada muestra un único fotograma del fondo). Si el CDN no carga, todo el contenido se muestra igual.

## SEO incluido

- Title: «Diseño web y reputación online para negocios y hostelería en Andalucía | Reselia Studio».
- JSON-LD `ProfessionalService` con las 8 provincias como zona de servicio, teléfono, planes de precio y enlace a Reselia; `FAQPage` con las 6 preguntas.
- Open Graph, sitemap y robots.

## Siguiente paso de SEO

Páginas propias por ciudad o sector (por ejemplo, «Diseño web para restaurantes en Málaga») con contenido distinto en cada una.
