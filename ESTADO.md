# Estado: web de Cotomaya Venezuela

## Hecho
- 27-11-2026 (prompt 34h): repo propio con GitHub Pages y dominio `cotomayaturismo.com` (comprado en Porkbun, vence 27-11-2027). Mismo método que chaletrancholuis.com y Golondrinas: CNAME en el repo, DNS en Porkbun (4 registros A de GitHub y CNAME `www`), HTTPS obligatorio. Se conservan los registros de correo de Porkbun (MX y SPF).
- Canónica en cada página, Open Graph, datos estructurados (portada), sitemap.xml y robots.txt con el dominio nuevo. Diseño y textos sin cambios.
- Regreso: etiqueta `antes-de-dominio` en Paginas_webs.

- 27-11: repo Thecarlos583/cotomaya creado, GitHub Pages con certificado aprobado y HTTPS obligatorio. DNS de Carlos en Porkbun revisados (4 A, CNAME `www`, MX y SPF intactos). http y www redirigen a https://cotomayaturismo.com/.
- 27-11: `Paginas_webs/cotomaya` quedó como redirecciones página por página al dominio (con su ?id=), noindex; se borraron sus fotos y datos.
- 27-11: revisada en línea en 375 px y 1440 px: portada, hospedajes (filtro Apartamentos: de 21 a 6), ficha P32 y contacto. Sin desborde, sin fotos rotas, WhatsApp correctos.

## Pendiente
- Aviso en la consola que ya existía: Casa en Adícora, Hacienda en Yaracuy y Posada RB40 no tienen `categoria` en propiedades.json (falta que la clienta diga cuál).
- Aviso legal y Términos de reserva siguen en borrador hasta que la clienta mande sus datos.
