# Flores para ti 🌹

Tarjeta animada hecha en código: un ramo de lirios araña que florece, con brillo suave, pétalos que caen, música de piano generada con código y un mensaje que se escribe solo.

Todo está en un solo archivo: `index.html`.

## Cómo cambiar el mensaje

Busca el bloque `<main id="msg">`. Cada `<p>…</p>` es una línea que se escribe sola:

- `<h1 id="ttl">` es el título.
- `class="hi"` es la línea rosada en negrita.
- `class="last"` es la línea grande en rojo.
- `class="sig"` es la firma.

El texto de la portada está en `<h2>` dentro de `<div id="intro">`.

## Cómo cambiar la música

Busca `const MEL` (las notas de la melodía) y `const CHORDS` (los acordes).

- Cada número es una nota: 60 = Do central, 62 = Re, 64 = Mi, y así.
- `null` es un silencio.
- En `const sp=60/72/2`, el `72` es la velocidad (más alto, más rápido).
