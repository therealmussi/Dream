# Dream Sports — Career Simulator Suite

NBA · NFL · MLB · NHL · LNH · F1 · Ciclismo · Hall of Fame

Live: https://therealmussi.github.io/Dream/

Developed by Matteo Mussillon

## Struttura
- `index.html` — portale Dream (hub) con pop-up annunci configurabile (array `ANNOUNCEMENTS`)
- `dream-nba/`, `dream-nfl/`, `dream-mlb/`, `dream-nhl/`, `dream-lnh/`, `dream-f1/`, `dream-cyclo/` — build statiche (Vite) dei giochi
- `dream-site/` — Hall of Fame
- `sitemap.xml`, `robots.txt` — SEO / Search Console / Bing Webmaster

## Aggiornare un gioco
I sorgenti vivono in [`therealmussi/Appussi-stock`](https://github.com/therealmussi/Appussi-stock) (`<app>-src/`).
Dopo `npm run build`, copia la cartella `<app>/` buildata qui dentro e fai push: Pages si aggiorna da solo.

## Pop-up annunci
In `index.html`, array `ANNOUNCEMENTS`: `{ id, icon, title, text, cta, href }`.
Il primo annuncio non ancora chiuso viene mostrato; "Non mostrarlo più" lo salva in localStorage.
Cambia l'`id` a ogni nuovo annuncio.
