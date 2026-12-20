# Cambios pendientes de la web

Lista de trabajo a partir de la auditoría del 15/12/2026. Ordenada por impacto. Cada cambio de texto va en las dos versiones: castellano (`index.html`, `legal.html`) y euskera (`eu/index.html`, `eu/legala.html`).

## Hecho el 15/12/2026

- [x] Colores fijos en `site.css` y sin modo oscuro automático. `light-dark()` dejaba la portada en blanco en Safari/iOS anterior a 17.5, Chrome anterior a 123 y Firefox anterior a 120.
- [x] Titulares en grosor 700 (nuevo `fonts/overpass-latin-700-normal.woff2`, de @fontsource/overpass 5.3.1; se quita el de 800) y escala más contenida: H1 máx. 44 px, h2 máx. 32 px.
- [x] Antetítulo en la portada y H1 en castellano más corto: «Contabilidad para autónomos y ayudas para obras en comunidades».
- [x] Cabecera en móvil en una sola fila: por debajo de 640 px solo quedan el logo (que lleva a la portada) y el botón de idioma.
- [x] Ilustración oculta por debajo de 880 px.
- [x] Estados hover en botones y enlaces.
- [x] Título de pestaña descriptivo.
- [x] Quitada la etiqueta `<meta name="claude:search">` de las cuatro páginas.
- [x] Contraste de `.pay` (#155f99, 5,9:1).
- [x] Pie: coma en lugar de «·» (en Overpass sale mal espaciado) y menos relleno.
- [x] Enlaces de WhatsApp con mensaje predefinido, para saber qué contactos llegan desde la web.

## Hecho el 15/12/2026 (segunda revisión)

- [x] Foco del teclado visible en las tarjetas de la portada (antes era blanco sobre blanco).
- [x] «Cómo trabajamos» en una sola columna por debajo de 1024 px.
- [x] Tamaños de letra en rem: respetan el tamaño de letra que cada persona elige en su navegador.
- [x] El bloque azul de la portada (H1, texto y teléfonos) pasa de `<header>` a `<main>`. Nueva clase `.head` para la cabecera con solo la barra superior.
- [x] Privacidad: aclarado que no recogemos datos a través de la web; añadido Gmail (Google) en «Destinatarios» y una fila de transferencias internacionales.
- [x] «ITE» desarrollada en castellano: «ITE (Inspección Técnica de Edificios)».
- [x] El número de las tarjetas de la portada es texto, no enlace: el botón «Llamar» ya lleva al mismo sitio.
- [x] Enlaces internos a `./`, `eu/` y `../` en lugar de `index.html`.
- [x] Menú de móvil hasta 720 px (entre 641 y 720 el menú en euskera bajaba a otra línea).
- [x] Espacio entre la lista de contacto y la nota de debajo.
- [x] Precarga de las fuentes 400 y 700.
- [x] Estilos de impresión.
- [x] Teléfonos y correo de la lista de contacto sin cortes de línea.
- [x] Espacio entre el título y el texto de cada paso (el texto plano salía «casoRevisamos»).
- [x] Meta description en castellano más corta (de 163 a 144 caracteres).

## Alta

- [ ] **Volver a mostrar el euskera (oculto desde el 20/12/2026).** Se ocultó para conectar el dominio sin esperar a la revisión. Las páginas `eu/` siguen en el repositorio, pero no están enlazadas y `eu/index.html` lleva `noindex`. Para mostrarlo, cuando el euskera esté revisado:
  - `index.html`: sustituir los dos comentarios «Euskera oculto…» por `<a class="lang" href="eu/" hreflang="eu" lang="eu">Euskaraz</a>` (cabecera) y `<a href="eu/" hreflang="eu" lang="eu">Euskaraz</a>` (pie), y volver a poner en `<head>` `<link rel="alternate" hreflang="es" href="https://zuzenkontuak.com/">` y `<link rel="alternate" hreflang="eu" href="https://zuzenkontuak.com/eu/">`.
  - `legal.html`: sustituir los dos comentarios por `<a class="lang" href="eu/legala.html" hreflang="eu" lang="eu">Euskaraz</a>` y `<a href="eu/legala.html" hreflang="eu" lang="eu">Euskaraz</a>`.
  - `eu/index.html`: quitar `<meta name="robots" content="noindex">` y volver a poner los dos `<link rel="alternate">`.

- [ ] **Revisión del euskera por un hablante nativo.** Todos los textos, párrafo a párrafo en castellano y euskera, están en el documento «Textos de la web de Zuzen Kontuak para revisión» (https://claude.ai/artifact/NbPKqkn1R2HfyMX13L7Bwj). Incluye los textos nuevos del 15/12/2026: antetítulo «Irungo aholkularitza (Gipuzkoa)», título «Zuzen Kontuak · Irungo aholkularitza» y mensaje de WhatsApp «Kaixo, webgunetik idazten dizuet.». En `eu/legala.html`, propuestas de la segunda revisión:
  - «Pribatutasuna», primera frase: «…ez du cookierik erabiltzen, eta guk ez dugu haren bidez datu pertsonalik biltzen.» (antes: «…ez du cookierik erabiltzen eta ez du datu pertsonalik biltzen.»).
  - «Hartzaileak», frase nueva: «Posta elektronikorako Gmail erabiltzen dugu, Googleren zerbitzu bat.».
  - Fila nueva «Nazioarteko transferentziak»: «Google, Meta eta GitHub Estatu Batuetan daude; beraz, datu batzuk Europar Batasunetik kanpo trata daitezke, Datuak Babesteko Erregelamendu Orokorrak aurreikusitako bermeekin.».

- [ ] **Revisión legal de la privacidad.** Que quien os asesore en protección de datos revise los cambios del 15/12/2026 en `legal.html` (Gmail en «Destinatarios» y la fila «Transferencias internacionales»). Si algún día cambia el correo de contacto, revisar también la mención a Gmail.

- [ ] **«Quiénes somos» con personas.** Ahora es una sola frase. Hay que poner quién atiende cada teléfono, la experiencia y el horario. Si se publica una dirección, que sea solo la de una oficina abierta al público. Faltan los datos de los socios (ver abajo).

  ```html
  <div>
    <h2>Quiénes somos</h2>
    <p>Llevamos [N] años con la contabilidad de autónomos y las ayudas de comunidades en Irun.</p>
    <ul class="contact">
      <li><span>Autónomos y sociedades</span><b>[Nombre]</b></li>
      <li><span>Ayudas a comunidades</span><b>[Nombre]</b></li>
      <li><span>Horario</span><b>[días y horas]</b></li>
    </ul>
  </div>
  ```

- [x] **Dominio propio.** Hecho el 20/12/2026: zuzenkontuak.com conectado a GitHub Pages (registros A y CNAME www en Squarespace), certificado emitido y «Enforce HTTPS» activado. El correo de contacto sigue siendo `zuzenkontuak@gmail.com` (decisión del 14/12/2026); el reenvío de info@zuzenkontuak.com es opcional y no está previsto, así que no hay que cambiar el correo en las páginas.

## Media

- [ ] **Vista previa al compartir (Open Graph), icono para iPhone y canonical.** Hacerlo cuando el dominio esté conectado, porque las URL tienen que ser absolutas. Necesita dos imágenes: `og.png` (PNG de 1200×630; WhatsApp no acepta SVG) y `apple-touch-icon.png` (180×180).

  En `index.html`, dentro de `<head>`:
  ```html
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="Zuzen Kontuak">
  <meta property="og:title" content="Zuzen Kontuak · Asesoría en Irun">
  <meta property="og:description" content="Contabilidad e impuestos para autónomos y pequeñas sociedades, y ayudas para obras en comunidades de propietarios de Gipuzkoa.">
  <meta property="og:image" content="https://zuzenkontuak.com/og.png">
  <meta property="og:url" content="https://zuzenkontuak.com/">
  <meta property="og:locale" content="es_ES">
  <link rel="canonical" href="https://zuzenkontuak.com/">
  <link rel="apple-touch-icon" href="apple-touch-icon.png">
  ```
  En `eu/index.html`, lo mismo con los textos en euskera, `og:url` y `canonical` a `https://zuzenkontuak.com/eu/`, `og:locale` `eu_ES` y `href="../apple-touch-icon.png"`.

- [x] **Ilustración de portada.** Quitada el 15/12/2026; los teléfonos pasan a la columna derecha de la portada. Si más adelante hay fotos reales (equipo, oficina o un edificio rehabilitado con permiso de uso), se pueden poner una por apartado.

- [ ] **Bloques de teléfono repetidos.** El 677 172 186 con «Llamar/WhatsApp» sale tres veces en la portada. La banda de administradores tiene la columna derecha casi vacía. Opción: convertirla en un recuadro dentro de «Comunidades», con una frase y un botón.

- [ ] **Textos.**

  | Dónde | Actual | Propuesta |
  |---|---|---|
  | Administradores | «La comunidad y tú os ahorráis el trámite» | Reescribir; la construcción es forzada |
  | Autónomos | «Toda nuestra clientela es de Gipuzkoa, así que trabajamos siempre con la normativa foral» | «Trabajamos con la normativa fiscal foral de Gipuzkoa» |
  | Lista de autónomos | «Trámites puntuales para particulares» | Sacarlo de la lista: «También hacemos trámites puntuales para particulares» |
  | Lista de comunidades | «Ayudas individuales para cada vecino» | Decir qué ayudas son y quién las pide |
  | Comunidades | No se nombra ningún programa | Nombrar los programas que se tramitan de verdad |
  | Autónomos | Faltan servicios | Si se siguen ofreciendo, añadir nóminas, seguros sociales y renta |
  | Autónomos | No hay «Cómo trabajamos» | Explicar cómo se mandan los documentos (WhatsApp o correo) y qué incluye la cuota |
  | Todo | Tú (autónomos, administradores) y vosotros (comunidades) | Decidir el tratamiento, también si se usa usted con comunidades |

## Baja

- [ ] **Botones con nombre accesible.** Hay seis enlaces que se llaman solo «Llamar» o «WhatsApp». Ejemplo:
  ```html
  <a class="btn fill" href="tel:+34677172156" aria-label="Llamar al 677 172 156, autónomos y sociedades">Llamar</a>
  ```
  En euskera, texto equivalente revisado por el hablante nativo.

- [ ] **Página 404 propia.** Ahora sale la genérica de GitHub, en inglés. Crear `404.html` cuando el dominio esté conectado, con rutas absolutas (`/site.css`), porque GitHub la sirve en cualquier ruta.
  ```html
  <!DOCTYPE html>
  <html lang="es">
  <head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Página no encontrada · Zuzen Kontuak</title>
  <meta name="robots" content="noindex">
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/site.css">
  </head>
  <body>
  <main class="band"><div class="doc wrap">
    <h1>Esta página no existe</h1>
    <p>Puede que el enlace esté mal escrito o que la página haya cambiado de sitio.</p>
    <p lang="eu">Ez da orria aurkitu. [Revisar con el hablante nativo]</p>
    <div class="btns"><a class="btn fill" href="/">Ir a la portada</a><a class="btn" href="/eu/" lang="eu">Euskaraz</a></div>
  </div></main>
  </body>
  </html>
  ```

- [x] Pasar a `site.css` los estilos inline de `legal.html` y `eu/legala.html`: ahora la cabecera usa la clase `.head` y se quita el `margin-inline:auto` sobrante (15/12/2026).
- [ ] Reescribir `site.css` con una propiedad por línea, para que se lea mejor y los cambios se vean claros en GitHub.
- [ ] Cambiar el `<b>` de las tarjetas por `<p class="label">` y ajustar `.card b` en el CSS.
- [ ] `logo.svg` no se usa en ninguna página: servirá para hacer `og.png`; después, borrarlo.
- [ ] Optimizar los SVG del logo (exportación de Canva, 18,8 KB cada uno).
- [ ] Añadir `hreflang="x-default"` apuntando a la versión en castellano.

## Datos que faltan de los socios

- Nombre (y foto, si se quiere) de quién atiende cada teléfono, y desde cuándo.
- Horario de atención, y si la dirección se puede publicar como oficina.
- Programas de ayudas que se tramitan y qué son exactamente las «ayudas individuales».
- Si se siguen ofreciendo nóminas, seguros sociales y renta.
- Tratamiento: tú, vosotros o usted.
