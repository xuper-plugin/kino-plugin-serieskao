# Changelog

## 0.6.1

- On the TV, the Telegram welcome sits in the middle of the screen and the floating Telegram button no longer shows

## 0.6.0

- Telegram welcome: «Continuar» button as visible as «Unirme», an X in the top right corner, Kino's link sheet says «Vas a salir al grupo de Telegram oficial de Kino», the switch is kept 5 minutes and retried a minute after a failed read (telegram module as in DoramasYT Plus 0.8.6).

## 0.5.0

- The Telegram welcome now shows on phones (std 1.12.1, telegram 1.2.0): drawn in place of the home instead of a pop-up that Kino dropped when the background loading redrew the screen; marked seen on Close or Join

## 0.4.0

- Telegram (std 1.12.0), behind the owner's remote switch (xuper-plugin/kino-assets config.json, read on opening, kept 15 min): a welcome picture once per device (TV: QR to scan; phone: tap or Join) and a Telegram floating button on the home

## 0.3.15

- The catalog door also lists a series' episodes, for the author's other plugins (std 1.10.1)

## 0.3.14

- Home: every row carries the type Kino files it under (Series, Películas, Anime newest first, Infantil from the Familia genre, Doramas)

## 0.3.13

- Categorías: every genre tile now shows a picture (a well-known TMDB backdrop per genre, no extra requests)

## 0.3.12

- Servers ordered by how well each hoster plays (kino-resolver's ranking), in your language first (std 1.9.2)

## 0.3.11

- A rich Home that opens at once: a ready slider (TMDB backdrops and synopses) and at least 4 rows in the repository's snapshot (std 1.8.1)

## 0.3.10

- The Home opens from a ready copy in this repository (home/<tab>.json, refreshed every 6 hours), the site only as a fallback (std 1.8.0)

## 0.3.9

- Back arrow instead of the X: leaving goes back to where you came from (std 1.7.1)

## 0.3.8

- Catalog door: Da-Video finds titles here (std 1.7.0)

## 0.3.7

- Kino's own settings form shows again in Ajustes (settingsIn both); Retry keeps the queued work (std 1.6.2)

## 0.3.6

- Back closes the search box (the screen declares onBack while searching) instead of the whole screen (std 1.6.1)

## 0.3.5

- Tabs load again: the previous version used a timer Kino does not have, so every tab failed; a tab Kino cut short now offers Retry (std 1.6.0)

## 0.3.4

- Back closes the search box instead of the screen; a tab that takes too long offers Retry instead of skeletons; fewer TMDB lookups per tick (std 1.6.0)

## 0.3.3

- The standard screen catches up: a hero from TMDB backdrops when the site has none, TMDB lookups three at a time, one card shape per rail, a row's English title (std 1.5.1)

## 0.3.2

- Cards get their TMDB id again and slides their title logo (std 1.3.0): std 1.1.0 had stopped every TMDB lookup.

## 0.3.1

- The bar reacts at once (std 1.1.0): opening and closing the search no longer calls the plugin, and Ajustes no longer waits behind the other tabs, which now load when selected.

## 0.3.0

- The standard xuper-plugin screen (src/std 1.0.0): one bar with the logo and the name, Buscar (the words go to Kino's own search) and Ajustes (Kino's own form of the settings, and the donation); a hero of slides; cards and slides open Kino's own title page. The plugin's own title and search pages are gone. apiVersion 30 (Kino 0.9.91).

## 0.1.3

- Home (and every call) leaves at its own budget: Kino waits for every request a call left running before it delivers the answer, so a Home that skipped a slow row was still held until that request ended or retried (measured on users' devices: Home ran 21-34 s with rows logged as skipped, and Kino threw the answer away at 20 s). The plugin now asks Kino to drop what a call leaves running (`globalThis.__kinoDropPendingFetches = true`, read by Kino 0.9.55 and later; an older Kino ignores it), with a test (`test/dropFetches.test.mjs`).

## 0.1.2

- Home answers inside Kino's 20 s. Measured on users' devices (TV boxes and sticks) Home ran 21-26 s and Kino threw the whole answer away: the rows were asked with `Promise.all`, so the slowest site (each request may wait 15 s) decided. Now the rows are asked together and the ones that answer inside 11 s are shown; slow ones go on filling the cache for the next opening, and the last Home that worked is kept (12 h) for when none answers in time (`src/util/home.js`, tests in `test/home.test.mjs`).

## 0.1.1

- The site lists its newest series before they have any episode, and they came first in "Series recientes": opening one ended in "no episodes". Those rows now leave out a series whose page lists no episode, a new row "Últimos episodios" (the site's own latest episodes, so always something to play) comes first, and a title without episodes says so plainly.
  / El sitio lista sus series más nuevas antes de que tengan episodios, y salían primero en «Series recientes»: abrir una terminaba en «no hay episodios». Esas filas ahora dejan fuera una serie cuya página no lista episodios, una fila nueva «Últimos episodios» (los últimos del propio sitio, así que siempre hay algo que reproducir) va primero, y un título sin episodios lo dice claro.

## 0.1.0

- First version: a section of its own with five tabs (news, series, movies, anime, doramas), the home rows, the 19 genres of the site with their paged lists, search (also inside a list), a movie's page, seasons and episodes and downloads. Players are Embed69's: per language, StreamWish, VidHide and VOE, the first that opens plays and the rest wait in the player's Servidor menu. When Kino knows the series by its title, the episodes also carry its stills and synopses.
  / Primera versión: sección propia con cinco pestañas (novedades, series, películas, anime y doramas), las filas de inicio, los 19 géneros del sitio con sus listas por páginas, búsqueda (también dentro de una lista), ficha de película, temporadas y episodios y descargas. Los reproductores son los de Embed69: por idioma, StreamWish, VidHide y VOE; abre el primero que funcione y los demás quedan en el menú Servidor del reproductor. Cuando Kino conoce la serie por su título, los episodios traen además su imagen y sinopsis.
