# TV Home — Launcher para Android TV

Launcher personalizado para un TV box Amlogic (Android 9 / 720p). Muestra un inicio estilo
Google TV con filas de pósters, pestañas y un rail de apps instaladas.

## Qué hace

- Inicio con hero, pestañas (Para ti / Películas / Series / Apps / Biblioteca) y filas de apps.
- Catálogo de películas y series con pósters, año, rating y sinopsis en español,
  obtenido de la API de TMDB (con TVMaze como respaldo cuando no hay llave configurada).
- Ficha de detalle con sinopsis y botón para buscar el tráiler en YouTube.
- Abre las apps de streaming instaladas en el dispositivo.

## Qué NO hace

- No aloja, reproduce, descarga ni distribuye contenido audiovisual.
- No es un servicio de streaming ni un agregador de fuentes.
- No monetiza ni muestra publicidad.
- Solo presenta metadatos (título, sinopsis, póster) y lanza la aplicación que el usuario ya tiene.

## Uso de la API de TMDB

- Uso **personal y no comercial**.
- Los datos se consultan al abrir la app y se cachean en memoria del dispositivo.
- Los pósters e imágenes se cargan desde `image.tmdb.org`.
- Atribución: este producto usa la API de TMDB pero no está respaldado ni certificado por TMDB.

## Estado

Prototipo personal en uso en un solo dispositivo. Código no publicado; este repositorio
existe como referencia de la aplicación para el registro de la API.

## Archivos

- `TVHome.apk` — build firmado con llave de depuración, solo para instalación local.
- `inicio.png` — captura del inicio con el catálogo de TMDB.
- `detalle.png` — captura de la ficha de detalle con backdrop y sinopsis.
- `creditos.png` — captura donde se ve la atribución a TMDB dentro de la app.

## Atribución

Este producto usa la API de TMDB pero no está respaldado ni certificado por TMDB.
Los metadatos y las imágenes del catálogo son propiedad de TMDB y sus proveedores.

Dentro de la app la atribución aparece en dos lugares: en la barra superior
(`TMDB`) y en la pestaña **Biblioteca**, junto con el aviso de que la aplicación
no aloja, reproduce ni distribuye contenido audiovisual.
