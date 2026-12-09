# My Daily Frequencies: scroll de álbumes

## Subirlo a GitHub Pages
1. Descomprime el zip. Dentro están `index.html`, `LEEME.md` y la carpeta `img/`.
2. En GitHub, crea un repositorio nuevo (por ejemplo `my-daily-frequencies`), público.
3. Pulsa **Add file → Upload files** y arrastra `index.html` y la carpeta `img` enteros. `index.html` tiene que quedar en la raíz del repositorio, no dentro de otra carpeta. Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En "Branch" elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. En uno o dos minutos la web estará en `https://TU-USUARIO.github.io/my-daily-frequencies/`.

En GitHub Pages las canciones suenan con el reproductor de Spotify. En la vista previa de claude.ai no suenan.

## Cómo está hecho
Todo está en `index.html`; las portadas están en `img/portadas/01.jpg … 19.jpg`.

### 1. Carrusel de CDs
24 canciones, de la más escuchada a la menos. Lista `SONGS`: [id de Spotify, título, artista, reproducciones (27 oct 2025 – 27 oct 2026), nº de portada, color si no hay portada].
Al pasar el ratón el CD se desliza; al pulsarlo se abre la caja a la derecha y suena.

### 2. Reloj (24 horas)
Un solo scroll hacia abajo. Cada disco es una hora (00–23, hora de Madrid) con la canción que más escuchas a esa hora. Lista `HS`: [id, título, artista, reproducciones a esa hora, nº de portada]. `HMIN` es el minuto típico en que suena.

### 3. Mi semana y la música
Desde el reloj, el scroll avanza paso a paso:
- primero las 7 cajas (lista `PICK`) se ponen en fila y la página se para con el título "Mi semana y la música";
- con otro scroll las cajas se abren, los CD caen en un montón y baja una bandeja de CD.
Arrastra un disco a la bandeja (o púlsalo) para escucharlo; "Expulsar disco" lo devuelve al montón. Posiciones del montón en `PILE`.

## Añadir o cambiar una portada
Copia la imagen a `img/portadas/` con el siguiente número libre (por ejemplo `20.jpg`) y pon ese número en la canción dentro de `SONGS`. Si en `index.html` cambias `length:19` por el nuevo total, se cargará.
