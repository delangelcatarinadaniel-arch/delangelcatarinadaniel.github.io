Traductor Japonés ⇄ Español: sitio estático (sin servidor ni instalación).

Archivos:
  index.html        página principal
  css/style.css     estilos
  js/jis-data.js    catálogo de 6 942 caracteres (JIS X 0208)
  js/app.js         toda la lógica

Cómo publicarlo (gratis):
  - Netlify: entra a app.netlify.com/drop y arrastra esta carpeta.
  - GitHub Pages: sube los archivos a un repositorio y activa Settings > Pages.
  - Cloudflare Pages / Vercel: crea un proyecto estático y sube la carpeta (sin comando de build).
  - Hosting normal: sube todo a public_html conservando las carpetas.

Para probarlo en tu equipo, abre index.html con doble clic.

Notas:
  - Usa HTTPS (todos los servicios de arriba lo dan): el audio y el guardado funcionan mejor así.
  - La traducción en línea, los kanji nuevos, el audio de respaldo y el orden de trazos usan servicios
    externos (Google Translate gtx, MyMemory, kanjiapi.dev, KanjiVG vía jsDelivr) y necesitan internet.
  - El progreso se guarda en el navegador de cada visitante (localStorage); no hay cuentas ni base de datos.
  - Datos de trazos: KanjiVG (c) Ulrich Apel, licencia CC BY-SA 3.0.
