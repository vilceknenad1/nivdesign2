# NIV DESIGN

Portfolio sajt u obliku 3D knjige. Statičan sajt, bez instalacije i bez build koraka.

## Objavljivanje na GitHub Pages

1. Napravi javni repozitorijum sa imenom `nivdesign2`.
2. Otpremi ceo sadržaj ovog foldera, tako da `index.html` bude u korenu.
3. Settings, Pages, Source: Deploy from a branch, grana `main`, folder `/ (root)`, Save.
4. Posle minut-dva sajt je na https://vilceknenad1.github.io/nivdesign2/

Ako repozitorijum nazoveš drugačije ili povežeš svoj domen, promeni adresu
`https://vilceknenad1.github.io/nivdesign2/` na vrhu fajla `index.html` (canonical, og:url, og:image).

## Izmene

- **Radovi:** lista `PROJECTS` u `index.html`. Za svaki rad u folder `work/` idu
  `ime.mp4` (snimak 16:10, 1280x800, bez zvuka) i `ime.webp` (prva slika).
- **Kontakt:** potraži `nivdesign.rs` i `+381` u `index.html`.
- **Scena:** folder `scene/` sadrži renderovane slike stola i predmeta.
  `scene/p/` je za telefon, `scene/m/` za manje uređaje.

## Pokretanje na računaru

Dupli klik na `index.html` ne radi, jer pregledač tada blokira učitavanje fajlova.
U folderu pokreni `python3 -m http.server` i otvori http://localhost:8000
