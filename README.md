<p align="center">
  <img src="./Kaze-Github.jpg" alt="Kaze Extensiones Banner" width="600" />
</p>

# Kaze Extensiones

Repositorio oficial de extensiones OTA para **Kaze** (`https://github.com/Jhonnyer457/Kaze-Extensiones`).

## Estructura del repositorio
- `index.json`: Manifiesto principal que Kaze consulta para listar extensiones y detectar actualizaciones (`version`).
- `extensions/anime/`: Definiciones de extracción para **Henaojara**, **Tío Anime**, **AnimeNinja**, **AnimeAV1**, **Latanime** y **AnimeLHD**.
- `extensions/movies_series/`: Definición multi-dominio con fallback automático para **Inkapelis** (8 dominios).
- `extensions/manga/`: Definiciones de extracción para **Manga.In**, **LeerCapitulo** y **MangasOni**.

## Actualizaciones OTA
Para publicar una actualización de una extensión sin recompilar el APK de Kaze:
1. Edita el archivo JSON correspondiente o su lógica en el repositorio.
2. Incrementa el campo `"version"` tanto en el archivo de la extensión como en `index.json`.
3. Haz commit en la rama `main`.
4. 
