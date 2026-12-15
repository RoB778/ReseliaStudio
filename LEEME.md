# Reselia Studio: web de la agencia

## Archivos

- `index.html`: la web completa (HTML y CSS, sin frameworks).
- `aviso-legal.html`, `privacidad.html`, `cookies.html`: textos legales base.
- `img/`: capturas de las webs de demostración en WebP, en tres tamaños, más `og.jpg` para compartir.
- `fonts/`: Geist e Instrument Serif alojadas en la propia web (sin peticiones a Google Fonts).
- `robots.txt`, `sitemap.xml`, `favicon.svg`.

## Antes de publicar

1. **Dominio**: sustituir `https://www.TU-DOMINIO.es/` en `index.html` (canonical, Open Graph, JSON-LD), `robots.txt` y `sitemap.xml`.
2. **WhatsApp**: ya apunta al 722 180 111 con este mensaje predefinido: «Hola, vengo de vuestra web. Tengo un negocio de [tipo de negocio] en [localidad] y me gustaría ver la demo gratis de mi web.» Para cambiarlo, edita `WA_TEXT` o el enlace `wa.me/34722180111?text=…` en `index.html`.
3. **Textos entre corchetes**: `[7] días`, las altas `[290]` y `[490]`, y en el JSON-LD `[EMAIL]`.
4. **Webs de ejemplo**: son demos de negocios inventados. Cuando tengas clientes reales (con su permiso), sustituye las capturas de `img/` manteniendo los nombres.
5. **Textos legales**: completar titular, NIF, dirección y correo en las tres páginas legales, y que los revise tu gestoría.
6. **Formulario**: conectarlo a un servicio de envío (Formspree, Netlify Forms o tu propio backend). Ahora solo cambia el texto del botón.
7. **Precios**: revisar cuotas y altas antes de publicarlas; el JSON-LD toma las cuotas mensuales de la sección de precios.

## SEO incluido

- Title y descripción con "diseño web en Granada y Andalucía".
- H2 específico: "Diseño web en Granada y en toda Andalucía", con zonas en persona (Granada) y por videollamada (resto de provincias).
- JSON-LD `ProfessionalService` con las 8 provincias andaluzas como zona de servicio, planes de precio y enlace a Reselia; `FAQPage` con las preguntas frecuentes.
- Open Graph, etiquetas geo (`ES-AN`), sitemap y robots.

## Rendimiento y accesibilidad

- Imagen principal precargada; el resto con carga diferida y `srcset`.
- Sin peticiones a servidores externos al cargar.
- Menú móvil, barra fija de "Pide tu demo" y WhatsApp en el móvil.
- Animaciones al hacer scroll, desactivadas si el usuario pide reducir movimiento.

## Siguiente paso de SEO

Páginas propias por ciudad o sector (por ejemplo, "Diseño web para restaurantes en Granada", "Diseño web en Málaga") con contenido distinto en cada una.
