<p align="center">
  <img src="./Kaze-Github.jpg" alt="Kaze Extensiones Logo" width="220" />
</p>

# Kaze Extensiones

Repositorio oficial de extensiones OTA para **Kaze** (`https://github.com/Jhonnyer457/Kaze-Extensiones`)[span_1](start_span)[span_1](end_span).

## Estructura del repositorio
- `index.json`: Manifiesto principal que Kaze consulta para listar extensiones y detectar actualizaciones (`version`)[span_2](start_span)[span_2](end_span).
- `extensions/anime/`: Definiciones de extracción para **Henaojara**, **Tío Anime**, **AnimeNinja**, **AnimeAV1**, **Latanime** y **AnimeLHD**[span_3](start_span)[span_3](end_span).
- `extensions/movies_series/`: Definición multi-dominio con fallback automático para **Inkapelis** (8 dominios)[span_4](start_span)[span_4](end_span).
- `extensions/manga/`: Definiciones de extracción para **Manga.In**, **LeerCapitulo** y **MangasOni**[span_5](start_span)[span_5](end_span).

## Actualizaciones OTA
Para publicar una actualización de una extensión sin recompilar el APK de Kaze[span_6](start_span)[span_6](end_span):
1. Edita el archivo JSON correspondiente o su lógica en el repositorio[span_7](start_span)[span_7](end_span).
2. Incrementa el campo `"version"` tanto en el archivo de la extensión como en `index.json`[span_8](start_span)[span_8](end_span).
3. Haz commit en la rama `main`[span_9](start_span)[span_9](end_span).
