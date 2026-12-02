# Estado: web de Cotomaya Venezuela

## Hecho
- 27-11-2026 (prompt 34h): repo propio con GitHub Pages y dominio `cotomayaturismo.com` (comprado en Porkbun, vence 27-11-2027). Mismo método que chaletrancholuis.com y Golondrinas: CNAME en el repo, DNS en Porkbun (4 registros A de GitHub y CNAME `www`), HTTPS obligatorio. Se conservan los registros de correo de Porkbun (MX y SPF).
- Canónica en cada página, Open Graph, datos estructurados (portada), sitemap.xml y robots.txt con el dominio nuevo. Diseño y textos sin cambios.
- Regreso: etiqueta `antes-de-dominio` en Paginas_webs.

- 27-11: repo Thecarlos583/cotomaya creado, GitHub Pages con certificado aprobado y HTTPS obligatorio. DNS de Carlos en Porkbun revisados (4 A, CNAME `www`, MX y SPF intactos). http y www redirigen a https://cotomayaturismo.com/.
- 27-11: `Paginas_webs/cotomaya` quedó como redirecciones página por página al dominio (con su ?id=), noindex; se borraron sus fotos y datos.
- 27-11: revisada en línea en 375 px y 1440 px: portada, hospedajes (filtro Apartamentos: de 21 a 6), ficha P32 y contacto. Sin desborde, sin fotos rotas, WhatsApp correctos.

- 28-11 (prompt 34i): Casa C20 en Chichiriviche (10 fotos, 3 videos sin personas, horario y estadía mínima nuevos en la ficha, sin categoría). Apartamento P32 pasa a Condo DA32 privado, sin VIP (id apartamento-da32; propiedad.html?id=apartamento-p32 redirige por `ids_anteriores`). Villa A12 con 3 habitaciones + mezzanina (`habitaciones_extra`). Cada propiedad tiene su página propia `<id>.html` con Open Graph y foto 1200x630 en fotos/compartir/; botón Compartir (menú del teléfono o copia el enlace). Fichas con "Ver disponibilidad" (fijo abajo en el teléfono) y bloque "Dónde reservar": plataformas primero y WhatsApp después; sin botón flotante en hospedajes y fichas; las tarjetas dicen "Ver disponibilidad" y llevan a ese bloque. Redes Instagram y Facebook en pie, Contacto y sameAs. Regreso: etiqueta `antes-de-34i`.

- 30-11 (prompt 34j, primera tanda): Posada RB40 retirada a pedido de la clienta (sale de hospedajes, datos y sitemap; `posada-rb40.html` y `propiedad.html?id=posada-rb40` llevan a hospedajes por `config.propiedades_retiradas`; fotos guardadas fuera de lo publicado en `fotos-originales/posada-rb40-retirada`; en codigos.md marcada RETIRADA). Opiniones en Google de los tours náuticos (`config.opiniones_nautica`): línea + "Ver en Google" en la cabecera de Yates y lanchas y al final de cada embarcación. TikTok @cotomayaviaja en pie, Contacto y sameAs. VERSION 20261130a. Regreso: etiqueta `antes-de-34j`.
- 30-11 (prompt 34j, segunda tanda): hospedaje nuevo Suites Confort & Desayuno en Tucacas (posada, 37 habitaciones, hasta 105 huéspedes, 8 fotos; la foto del restaurante se recortó porque tenía letras en el vidrio; reserva solo por WhatsApp). Lancha deportiva verde (bloque nuevo: la "Lancha deportiva" que ya estaba es la blanca con toldo azul). Yate de 34 pies después del Sundancer 42 (el Carver 42 queda después, antes de las lanchas). Embarcaciones aceptan `recorrido` y `opcional`. Fotos originales en fotos-originales/ (no se publican). VERSION 20261130b.
- 30-11: 5 fotos más del hospedaje de Tucacas (13 en total), al final de la galería; en la fachada se tapó el logo del lugar con un parche de la misma pared. Dos fotos de piscina tienen niños bañándose.
- 02-12 (pedido de María): página nueva `quienes-somos.html` (Nosotros en el menú de computadora y Quiénes somos en el pie; la barra del teléfono queda igual) con su foto en el yate, textos que ya estaban aprobados (nosotros, Property Managers) y tarjetas a Hospedajes, Tours y yates, Viajes y Property Managers. Botón Compartir en todas las páginas: ícono en la cabecera, "Compartir esta página" en el pie y bloque "Comparta Cotomaya". En el teléfono abre el menú propio del equipo; en la computadora, una hoja con WhatsApp, Facebook, X, Telegram, Correo y Copiar enlace (y nota para Instagram y TikTok). Entre 900 y 1199 px el logo va sin el texto para que quepan los 7 enlaces. VERSION 20261202a. Regreso: etiqueta `antes-de-quienes-somos`.
- 02-12: enlaces limpios sin ".html" (cotomayaturismo.com/quienes-somos): canónica, Open Graph, sitemap y lo que se comparte; en el dominio, sitio.js le quita el ".html" a la barra de direcciones (en localhost no). Los enlaces viejos con ".html" siguen sirviendo. VERSION 20261202b.

## Pendiente
- Quiénes somos: que María revise el texto (hoy dice "María, al frente de Cotomaya Venezuela" y usa los textos de Nosotros que ya estaban); si quiere su historia propia, se cambia en `datos/textos.json` (claves `qs_*`).
- Suites Confort & Desayuno (posada-suites-tucacas): falta código y categoría.
- Yate de 34 pies: falta capacidad y horario (hoy no se muestran).
- Categoría de la Casa C20 y del Condo DA32 (quedaron sin categoría; la consola avisa, no rompe nada).
- A12 (Villa): la casa se vendió; después del 28-12 la clienta dice si sigue o se saca (`"activa": false`).
- Aviso en la consola que ya existía: Casa en Adícora, Hacienda en Yaracuy y Posada RB40 no tienen `categoria` en propiedades.json (falta que la clienta diga cuál).
- Aviso legal y Términos de reserva siguen en borrador hasta que la clienta mande sus datos.
