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

## Cómo poner tu propia música (mp3 o Spotify)

Al inicio del código, busca `const MUSICA` y llena **una sola** de las dos opciones:

```js
const MUSICA={
  mp3:'musica.mp3',   // archivo subido junto a index.html, o un enlace directo a un .mp3
  spotify:'',         // o un enlace de Spotify: 'https://open.spotify.com/track/...'
  volumen:.8
};
```

- **mp3:** sube tu archivo al repositorio con el mismo nombre que pongas (por ejemplo `musica.mp3`). Empieza a sonar sola cuando ella toca "Ábrelo". Si el archivo no carga, suena el piano.
- **Spotify:** copia el enlace de la canción, álbum o playlist (Compartir → Copiar enlace). Aparece un reproductor abajo y ella tiene que darle ▶; Spotify no deja que suene sola. Sin sesión de Spotify solo se escuchan 30 segundos.
- **Si dejas las dos vacías,** suena el piano hecho con código.

## Cómo cambiar el piano

Busca `const MEL` (las notas de la melodía) y `const CHORDS` (los acordes).

- Cada número es una nota: 60 = Do central, 62 = Re, 64 = Mi, y así.
- `null` es un silencio.
- En `const sp=60/72/2`, el `72` es la velocidad (más alto, más rápido).
