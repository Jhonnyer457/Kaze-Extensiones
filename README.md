<p align="center">
  <img src="./Kaze-Github.jpg" alt="Kaze Extensiones Banner" width="600" />
</p>

# Kaze Extensiones

Repositorio oficial de extensiones OTA para **Kaze** (`https://github.com/Jhonnyer457/Kaze-Extensiones`).

## Estructura del repositorio
- `index.json`: Manifiesto principal. Cada extensión debe llevar `definitionPath` (ruta de su JSON); Kaze lo usa para descargarla y compara `version` para avisar de actualizaciones.
- `extensions/anime/`: Definiciones de extracción para **Henaojara**, **Tío Anime**, **AnimeNinja**, **AnimeAV1**, **Latanime** y **AnimeLHD**.
- `extensions/movies_series/`: Definición multi-dominio con fallback automático para **Inkapelis** (8 dominios).
- `extensions/manga/`: Definiciones de extracción para **Manga.In**, **LeerCapitulo** y **MangasOni**.

## Actualizaciones OTA
Para publicar una actualización de una extensión sin recompilar el APK de Kaze:
1. Edita el archivo JSON correspondiente o su lógica en el repositorio.
2. Incrementa el campo `"version"` tanto en el archivo de la extensión como en `index.json`.
3. Haz commit en la rama `main`.
4. Espera ~1 minuto: GitHub sirve el archivo vía `raw.githubusercontent.com` y Kaze detecta la nueva versión.

## URL que debes poner en Kaze
```
https://raw.githubusercontent.com/Jhonnyer457/Kaze-Extensiones/main/index.json
```
(No uses la URL normal de github.com: esa devuelve una página HTML, no el JSON.)

## Logos
Cada extensión tiene su logo en `icons/<id>.png` (256x256, PNG). Para cambiarlo, sube un PNG con el mismo nombre y haz commit.

## Dominios
En `domains` pon solo la raíz del sitio (`https://sitio.com/`), sin rutas como `/inicio/`; las rutas van en `routes`.
