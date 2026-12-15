# My Daily Frequencies

Proyecto personal de Vera Blanch Rodà. Una web que relaciona mi rutina semanal con mi historial de escucha de Spotify (27 de octubre de 2025 – 27 de octubre de 2026).

**Web publicada:** https://verablanch.github.io/projectepersonal/

## Cómo funciona
La web tiene tres scrolls:
1. **Álbumes.** Un carrusel de 24 cajas de CD en 3D con las canciones que más he escuchado. Al pulsar una caja se abre y suena la canción.
2. **Horas.** Las cajas forman un reloj de 24 horas: la canción que más escucho en cada hora. Al pasar el ratón aparece la hora a la que suelo escucharla.
3. **Mi semana y la música.** Siete discos, uno por día. Se meten en el lector arrastrándolos o pulsándolos.

La música suena con el reproductor de Spotify y solo cuando se pulsa un disco; al hacer scroll se para.

## Estructura del repositorio
```
index.html            la web (HTML, CSS y JavaScript en un solo archivo, sin librerías)
img/portadas/         portadas de las canciones (01.jpg … 19.jpg)
docs/                 entrega de investigación (PDF)
docs/notas/           notas de trabajo del proyecto
```

## Datos
Las cifras y las listas de canciones están calculadas a partir de mi historial de Spotify y escritas directamente en `index.html` (listas `SONGS`, `HS` y `PICK`). Los archivos originales de Spotify no se incluyen porque contienen datos personales.

## Paleta
Gallery `#EFEFEF` · Lavender Rose `#EAA2E5` · Tidal `#E8F9A2` · Mulberry Wood `#5F0032` · Tipografía: Inter.
