# Instrucciones para Claude en este repositorio

Web estática de Zuzen Kontuak, una asesoría de Irun (Gipuzkoa). Está hecha en HTML y CSS, sin frameworks, y se publica con GitHub Pages desde `main`.

- Qué hay en cada archivo: `README.md`.
- Lista de trabajo pendiente, con el código de cada cambio: `PENDIENTE.md`.

## Reglas de la web

- Cada cambio de texto o de estructura va en las dos versiones: castellano (`index.html`, `legal.html`) y euskera (`eu/index.html`, `eu/legala.html`).
- El euskera lo revisa un hablante nativo, así que no lo reescribas. Si hace falta texto nuevo en euskera, propón una versión y anótala en `PENDIENTE.md` como pendiente de revisión.
- Nada de cookies, formularios, analítica ni recursos externos (fuentes, scripts o imágenes de otros servidores). Si alguna vez se añade algo de eso, hay que actualizar antes el aviso legal y la privacidad.
- No uses «gestoría administrativa» ni «gestor administrativo»: son denominaciones de una profesión colegiada.
- No inventes datos: nombres, horarios, servicios, programas de ayudas o cifras. Si faltan, déjalos como pendientes en `PENDIENTE.md`.
- Textos naturales y claros, sin tono comercial.
- En `site.css`, colores fijos del kit de marca. No uses `light-dark()`: deja la página en blanco en navegadores antiguos.

## Forma de trabajar

- Antes de cambiar archivos, explica qué vas a hacer y espera mi confirmación.
- Antes de subir cambios a `main`, pide confirmación: subirlos publica la web.
- Comprueba el aspecto en local (`python3 -m http.server`) a 1440, 820, 390 y 320 px antes de dar un cambio por bueno.
- Cuando termines un punto de `PENDIENTE.md`, márcalo como hecho y pon la fecha.
- Mensajes de commit en castellano.

## Comunicación

- Español peninsular y de tú.
- Respuestas directas, con explicaciones breves pensadas para alguien que empieza.
- Sin estimaciones de tiempo.
