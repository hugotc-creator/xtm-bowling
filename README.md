# XTM Bowling

Sitio web del pro shop **XTM Bowling** (Madrid): catálogo de productos, servicios del
taller y ubicación de la tienda. Es un sitio **estático** (HTML + CSS + JavaScript, sin
frameworks ni compilación) pensado para GitHub Pages.

## Estructura

```
index.html            Portada: hero, categorías, destacados, taller
catalogo.html         Catálogo con filtros, búsqueda, orden y detalle en modal
ubicacion.html        Dirección, mapa, horario y cómo llegar
aviso-legal.html      Aviso legal (LSSI-CE) — con huecos por rellenar
privacidad.html       Política de privacidad (RGPD) — con huecos por rellenar
data/productos.json   ← TODO el catálogo vive aquí
assets/css/styles.css Estilos (un solo archivo, por secciones)
assets/css/fonts.css  @font-face de las tipografías autoalojadas
assets/fonts/*.woff2  Archivo e Inter (variables, subconjuntos latinos)
assets/js/main.js     Utilidades comunes: precios, tarjetas, menú, boletín
assets/js/home.js     Portada: destacados y contadores por categoría
assets/js/catalogo.js Filtros, orden, búsqueda y modal
assets/js/ubicacion.js Marca el día de hoy y calcula si está abierto (hora de Madrid)
assets/img/*.svg      Ilustraciones propias (sin dependencias externas)
```

### Páginas

| Página           | Para qué está                                                        |
| ---------------- | -------------------------------------------------------------------- |
| `index.html`     | Portada. Gira alrededor de «una bola bien hecha cambia tu juego»       |
| `taller.html`    | El argumento largo: por qué importa el ajuste, proceso, servicios, FAQ |
| `catalogo.html`  | Catálogo con filtros, búsqueda y ficha en modal                        |
| `ubicacion.html` | Dirección, horarios y mapa bajo demanda                                |
| `aviso-legal.html`, `privacidad.html`, `404.html` | Legales y error                     |

## Ver el sitio en local

El catálogo se carga con `fetch`, así que hay que servirlo por HTTP (abrir el archivo
con doble clic no funciona):

```bash
cd xtm-bowling
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Editar el catálogo

Todo el catálogo está en [`data/productos.json`](data/productos.json). Cada producto es
un objeto con estos campos:

| Campo             | Qué es                                                                 |
| ----------------- | ---------------------------------------------------------------------- |
| `id`              | Identificador único en minúsculas y con guiones (se usa en los enlaces) |
| `nombre`          | Nombre comercial que se muestra                                         |
| `marca`           | Genera automáticamente el filtro de marcas                              |
| `categoria`       | `Bolas`, `Zapatos`, `Bolsas` o `Accesorios`                             |
| `precio`          | Número en euros, sin símbolo (`209` o `19.9`), o `null`                 |
| `precioAnterior`  | Precio tachado para ofertas, o `null`                                   |
| `art`             | Ilustración de reserva: `ball`, `shoe`, `bag`, `wrist`, `care`, `pins`  |
| `foto`            | Nombre del archivo en `assets/img/productos/`, o `null`                 |
| `badge`           | Etiqueta sobre la foto (`Nuevo`, `Oferta`, `Pro Shop`…) o `null`        |
| `destacado`       | `true` para que aparezca en la portada                                  |
| `stock`           | `disponible`, `ultimas` o `agotado`                                     |
| `descripcion`     | Párrafo del detalle                                                     |
| `especificaciones`| Pares `"Etiqueta": "Valor"` que forman la tabla del detalle             |

Añadir un producto = añadir un objeto más al array. Los filtros, los contadores de
categoría y el rango de precio se recalculan solos.

### De dónde salen los productos

Los 105 productos salen de `INVENTARIO.xlsx` (hoja `PRECIOS WEB`). Las filas que
repiten el mismo artículo por peso (14 LBS, 15 LBS) o por talla se agrupan en una
sola ficha, y los pesos y tallas disponibles pasan a la tabla de especificaciones.

### Precios

**Solo 10 productos llevan precio publicado**: los que traían la columna
`PRECIO PVP WEB` rellena en el Excel. El resto muestra «Consultar en tienda».

La columna `Precio Unit.` del Excel **no se publica**: son precios de compra
(MOTIV POWER PUCK 0,70 €, KR PURE SLIDE 1,98 €), y sacarlos a la web dejaría los
márgenes a la vista. Para publicar un precio, pon el número en `precio` dentro de
`data/productos.json`.

### Fotos de ambiente

Las fotos de pistas, bolos y bolas están en `assets/img/fotos/` y son todas
**CC0 1.0 (dominio público)**, localizadas con Openverse filtrando por esa licencia:
uso comercial permitido, sin atribución obligatoria. El origen de cada una queda
anotado en [`assets/img/fotos/CREDITOS.md`](assets/img/fotos/CREDITOS.md).

Dos condiciones para cualquier foto que se añada: licencia CC0 (o equivalente de uso
comercial libre) y **sin personas ni partes del cuerpo** en el encuadre.

### Fotos de producto

Las fotos están en `assets/img/productos/`, una por producto, con el mismo nombre
que su `id`. Son las imágenes oficiales de cada marca (Storm, Roto Grip,
900 Global, Motiv, Hammer, KR Strikeforce, Columbia 300, Strikeby, Turbo),
reescaladas a 560 px y guardadas en JPEG para que la página cargue rápido.

Cuando un producto no tiene `foto`, la tarjeta cae en la ilustración de `art`.
Para añadir una foto nueva: deja el archivo en `assets/img/productos/` (cuadrado,
560 px, nombre en minúsculas con guiones) y escribe ese nombre en `foto`.
`assets/js/main.js` solo acepta nombres de archivo simples (`^[a-z0-9-]+\.(png|jpg|webp)$`)
para que el JSON no pueda apuntar fuera de esa carpeta.

## Datos de la tienda

Son **datos de ejemplo** y hay que cambiarlos en estos sitios:

- **Dirección, horario, metro y buses:** `ubicacion.html`
- **Coordenadas del mapa:** el `src` del `<iframe>` y los enlaces de "Cómo llegar" en
  `ubicacion.html` (`bbox`, `marker`, `mlat`/`mlon`)
- **Horario que calcula "Abierto ahora":** la constante `HORARIO` en
  `assets/js/ubicacion.js` (debe coincidir con la tabla del HTML)
- **Teléfono y correo:** barra superior y pie de las tres páginas
- **WhatsApp:** la constante `WHATSAPP` en `assets/js/main.js` y los enlaces `wa.me`
  del HTML

## Iconos y página de error

- `favicon.ico` reúne 16, 32 y 48 px; `assets/img/favicon-source.svg` es el
  original del que salen, y `assets/img/apple-touch-icon.png` (180 px) es el
  icono para iOS. Si cambias el diseño, edita el SVG y vuelve a generar los PNG.
- `404.html` lo sirve GitHub Pages ante cualquier dirección inexistente. Lleva
  `<base href="/xtm-bowling/">` porque la URL fallida se queda en la barra del
  navegador y, sin eso, los estilos y los enlaces se romperían. **Si la web pasa
  a un dominio propio, cambia ese `href` a `/`.** Para verlo en local hay que
  hacer lo mismo temporalmente.

## Seguridad y privacidad

Decisiones ya aplicadas, por si hay que mantenerlas:

- **Sin cookies, sin analítica, sin almacenamiento local.** Por eso la web no
  necesita banner de cookies. Si algún día añades analítica, deja de ser cierto.
- **Tipografías autoalojadas.** No se usa Google Fonts, para no enviar la IP de
  cada visitante a un tercero. Si cambias de tipografía, descárgala y sírvela
  desde `assets/fonts/` en lugar de enlazar a un CDN.
- **Mapa bajo demanda.** El iframe de OpenStreetMap solo se inserta cuando el
  visitante pulsa el botón (`mapaBajoDemanda()` en `assets/js/ubicacion.js`).
- **Content-Security-Policy** declarada con `<meta>` en cada página: solo se
  cargan recursos del propio dominio, más el iframe de openstreetmap.org. Si
  añades un script, una fuente o un servicio externo, **hay que añadirlo también
  a la CSP de las cinco páginas** o el navegador lo bloqueará sin avisar.
- **Nada de HTML construido con datos sin escapar:** el texto de producto pasa
  por `esc()` o por `textContent`, y el campo `art` se valida contra una lista
  blanca de ilustraciones en `assets/js/main.js`.
- **Límite conocido:** GitHub Pages no permite enviar cabeceras propias, y
  `frame-ancestors` / `X-Frame-Options` se ignoran cuando van en `<meta>`. Es
  decir, no se puede impedir que alguien embeba la web en un iframe. Para
  cerrarlo haría falta servirla detrás de Cloudflare o de un hosting propio.

## Publicación

El sitio se publica con GitHub Pages desde la rama `main`. Cada `git push` actualiza la
web en un par de minutos. El archivo `.nojekyll` evita que GitHub procese el proyecto
con Jekyll.

## Pendiente

- **Precios:** 95 de los 105 productos salen como «Consultar en tienda» porque el
  Excel solo trae el PVP web de 10. Hay dos notas sueltas en la hoja
  («TODAS LAS BOLAS 25 EUROS MÁS» y «TODAS LAS BOLAS YA INCLUYEN LA PERFORACIÓN»)
  que no cuadran con los PVP de las bolas ya fijados (200–231 € frente a 149–159 €
  de coste), así que no se ha deducido ningún precio
- **28 fotos pendientes:** no están en la web oficial de su marca (Dexter, Genesis,
  Ace, SSS, Vise y Sweet bloquean el acceso o no publican catálogo; Storm no tiene
  ficha de Equinox Pearl, Gremlin Pearl, Rockstar ni Tropical Surge Midnight)
- **«RAPTOR» (230 €):** está publicada como «Motiv Raptor», porque Raptor es línea
  de Motiv, pero el Excel no dice si es la Pursuit, la Altitude o la Supreme
- Precios del taller en `catalogo.html`: están marcados como `dato-pendiente`
- **Rellenar los huecos legales:** en `aviso-legal.html` y `privacidad.html`
  busca `dato-pendiente` (salen resaltados en amarillo en la página) y sustituye
  razón social, NIF, dirección fiscal, datos registrales y fecha. Conviene que un
  asesor revise el texto final
- El boletín no tiene servidor: al enviar abre el correo del visitante con el
  alta escrita. Si quieres altas automáticas hace falta un servicio externo
  (Formspree, Mailchimp…) y entonces habrá que añadir su dominio a la CSP y
  revisar la política de privacidad
