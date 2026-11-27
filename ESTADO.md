# Estado: web de Cotomaya Venezuela

## Hecho
- 27-11-2026 (prompt 34h): repo propio con GitHub Pages y dominio `cotomayaturismo.com` (comprado en Porkbun, vence 27-11-2027). Mismo método que chaletrancholuis.com y Golondrinas: CNAME en el repo, DNS en Porkbun (4 registros A de GitHub y CNAME `www`), HTTPS obligatorio. Se conservan los registros de correo de Porkbun (MX y SPF).
- Canónica en cada página, Open Graph, datos estructurados (portada), sitemap.xml y robots.txt con el dominio nuevo. Diseño y textos sin cambios.
- Regreso: etiqueta `antes-de-dominio` en Paginas_webs.

## Pendiente
- Crear el repo Thecarlos583/cotomaya en GitHub (público, para Pages gratis), subirlo y activar Pages con el dominio y HTTPS obligatorio.
- Carlos: DNS en Porkbun (4 A de GitHub + CNAME `www`, sin tocar MX ni SPF).
- Cuando el dominio cargue con HTTPS: convertir `Paginas_webs/cotomaya` en redirecciones con `python _generadores/redirigir_copia.py "<Paginas_webs>/cotomaya" cotomayaturismo.com --borrar-resto` y revisar en 375 px y computadora (portada, hospedajes con filtros, una ficha, contacto).
- Ver "Pendientes de la clienta" en `agencia-carlos` y `clientes/cotomaya/pendientes-web.md`.
