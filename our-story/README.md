# Nuestra Historia — Volumen I

Un libro interactivo — el capítulo de los tres meses de Steven y Luisa.
Mismo universo que HOME, siguiente volumen.

## Qué hay adentro
- `index.html` — el libro. Se abre como un libro real: dos páginas a la
  vez (una izquierda, una derecha), cada una con sus propios detalles
  dibujados a mano (destellos, corazones, estrellas, un pedacito de
  cinta) además del contenido.
- `assets/lo-que-sonaba.mp4` — el video que se reproduce en "Lo Que
  Sonaba". Debe quedarse junto a `index.html`, dentro de `assets/`, o
  el video no cargará.

Sin build, sin dependencias que instalar — las tipografías cargan desde
Google Fonts, todo lo demás corre en el navegador.

## Cómo verlo
- Doble clic en `index.html` para abrirlo en cualquier navegador.
- En pantallas anchas se ven las dos páginas lado a lado, como un libro
  abierto sobre una mesa. En el celular (pantalla angosta) se acomodan
  una arriba y otra abajo, para que el texto no quede diminuto —
  siguen siendo las mismas dos páginas del "giro", solo apiladas.
- Desliza, usa las flechas o el teclado para pasar de página. Cada
  vuelta gira físicamente sobre el borde izquierdo, como una hoja real.

## Cómo enviárselo o subirlo a internet
Mismo flujo que con HOME:
1. Crea un repo nuevo en GitHub (público, por ejemplo `our-story`).
2. Sube `index.html` y la carpeta `assets/` completa a la raíz del repo.
3. Settings → Pages → deploy desde la rama `main`, carpeta raíz.
4. GitHub te da un link en vivo (algo como
   `https://<usuario>.github.io/our-story/`) — ese es el que le mandas.

Nota: si el repo es público, cualquiera con el link exacto podría ver
el video. Para algo tan privado, conviene un nombre de repo que no sea
obvio, o revisar si tu plan de GitHub permite Pages en un repo privado.

## Editar el contenido
Cada página vive dentro de un `<div class="leaf">` en `index.html`,
agrupadas de dos en dos dentro de `<div class="spread">` (una vuelta =
un spread = dos leaves). Busca el título del capítulo para encontrar el
texto que quieres cambiar. Cada leaf tiene un fondo temático (clase
`pat-sparkle`, `pat-heart`, `pat-star` o `pat-dot`) y stickers propios
(`<div class="sticker">` o `<div class="sticker seal">`) — se mueven
cambiando `top/left/right/bottom` en su `style`, o se quitan borrando
el bloque completo.

## Qué está hecho vs. qué era solo idea
Portada + Prólogo → Dos Mundos + El Idioma Que Creamos → Las Pequeñas
Cosas + Lo Que Amarte Me Ha Enseñado → Hogar + Si Pudiera Congelar Un
Momento → Lo Que Sonaba (el video) + Mañana → Epílogo + el cierre que
revela el lomo de HOME. Sin audio de fondo aparte del video del último
spread — el documento de diseño que compartiste dice "el silencio es
música", así que se dejó así a propósito.
