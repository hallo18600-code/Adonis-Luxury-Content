# ADONIS Slide-Studio

TikTok-Slideshows für Adonis Luxury, direkt im Handy-Browser. Gebaut nach dem Vorbild des Forma-Studios (`hallo18600-code/Forma/studio`).

## So funktioniert's

1. Seite öffnen (am iPhone: Teilen → „Zum Home-Bildschirm“).
2. Format wählen oder „Zufall“ lassen → „Neue Entwürfe“.
3. Entwurf antippen → „Alle in Fotos sichern“ → in TikTok als Foto-Slideshow posten.
4. „Text kopieren“ liefert die Caption mit Hashtags.

## Formate

Winternacht (Schnee & Lichter, ohne Intro) · Neu im Shop · Unter X € · Outfit-Ideen · Marken-Fokus · Welches? (A/B) · Old-Money-Regeln · Kollektion (4er-Raster) · Wie neu (Zustand)

Jeder Post: Titel-Slide → Teile → Abschluss-Slide („Link in Bio“). Drei Looks: Creme, Navy, Stein.

Letzte Folie ist immer die Handy-Folie: „Link In Bio!“ + zwei iPhones mit echten Shop-Screenshots (`assets/shop_home.jpg` = Startseite, `assets/shop_grid1.jpg` = Produkte). Luxus-Posts bekommen London im Winter als Hintergrund (`assets/end_london*.jpg`, Unsplash, freie Lizenz), alle anderen denselben Hintergrund wie die Outfit-Folien. Die Schriftfarbe richtet sich nach der Helligkeit hinter dem Text (hell → Navy, dunkel → Weiß). Neue Produkt-Screenshots als `shop_grid2.jpg` … ablegen und in `SHOP_GRIDS` in `index.html` eintragen.

## Teile

- `products.json` ist ein Export der aktiven Shop-Produkte (Marke, Name, Art, Preis, Größe, Zustand, Bilder). Bilder kommen direkt vom Shopify-CDN.
- Verkaufte Teile unter „Teile“ antippen → werden ausgeschaltet.
- Eigene Teile mit Foto hinzufügen (bleiben nur auf diesem Gerät gespeichert).
- Neue Produkte: `products.json` neu exportieren (Claude: „aktualisiere products.json im adonis-studio aus dem Shop“).

## Technik

Eine Datei (`index.html`), kein Build. Slides werden auf Canvas gezeichnet (TikTok-Vollbild 9:16: 1080×1920 bzw. 4K 2160×3840). Intro- und Abschlussbilder (3:4 mit Text) werden in voller Breite unten bündig gesetzt und oben mit ihrer Randfarbe aufgefüllt – nichts wird abgeschnitten. Freigestellte PNGs bekommen Schatten, Fotos mit Hintergrund werden als Karte gezeigt. Schriften lokal in `fonts/` (Open Font License).


Winter-Formate mit Intro (Winter Fits Rot, Bateman, Wolf of Wall Street, James Bond): erste Folie = Intro, danach Winternacht-Hintergründe (`bg/lux_alpennacht`, `lux_wienschnee`, `lux_schneestrasse` + Schnee-Bilder). In `LUX` steuert `winter: true`, welche Bilder dazugehören.

## Auflösung

Die Luxus-Hintergründe (`bg/lux_*`) und `assets/end_london.jpg` sind 9:16-4K (2160×3840) mit echter, weicher Objektiv-Unschärfe (Bokeh, in linearem Licht) plus feinem Korn – kein KI-Upscaling mehr (das hat die Bilder „verschmiert“). Skript: Original → auf 3840 px Höhe, mittig 2160 px breit, Disk-Blur Radius 14 px, Korn. Neue Hintergründe genauso anlegen.

Bekannte Personen (Wolf, Bond, Bateman, Winter Fits Rot – 9 Intro-Bilder, 9:16-4K –, Leo, Starboy, How I would dress, Autumn/Winter Fits For You, Niche): erste Folie = Intro, danach durchgehend **ein** Luxus-Hintergrund für alle Outfit-Folien (Helligkeit passend zu den Outfits), Abschluss mit London.

Winter Fits (Bateman): 7 weitere Intro-Bilder „OUTFITS“ im Schnee (`intro_bm_snow1–7`, 9:16-4K).


## Lifestyle, Shop und Basics

- **Lifestyle** (`v_guy`, `v_starter`, `v_duo`, `v_versus`): weißer Hintergrund, oben ein Auto, darunter ein passendes Fit mit einem echten Shop-Teil. Texte: `V_GUY`, `V_MOOD`, `V_DUO`, `V_VERSUS`, Anordnung: `VSLOT`. Autos, MacBook, Kopfhörer in `props/`.
- **Shop** (`v_guess`, `v_line`): echte Teile aus dem Shop mit Preis und Größe. Sie stehen in `teile.json` mit `shop: {handle, price, size}`, Bilder in `shop/`. Verkaufte Teile dort löschen oder im Studio unter „Teile“ ausschalten, Preise bei Änderungen anpassen (Stand 17.12.2026).
- **Basics** (`v_grid`, `v_pick`, `v_three`, `v_week`, `v_rate`): ruhige Fit-Boards.
- Seit 20.12.2026: immer mindestens 3 Runden (z. B. which knit? → which puffer? → which shoes?), erst danach die Shop-Folie.
- Jeder Post endet mit der Shop-Folie, die Adresse steht auch auf den hellen Folien und der Link-Hinweis im Text.

## Basics (seit 17.12.2026)
Essentials-Raster (`V_GRID`), Welches nimmst du? (`V_PICK`), 1 Teil 3 Looks (`V_THREE`), Montag bis Freitag (`V_WEEK`).

## Hashtags (seit 19.12.2026)
Jeder Post bekommt genau 5: Thema des Formats (`HASH`), dazu was wirklich zu sehen ist (Marke `H_BRAND`, Quarterzip, Porsche 911), aufgefüllt mit Mode-Tags. Alles in `hashtags()` in `index.html`.

## Einzelbilder (seit 22.12.2026)
`v_pics`, `v_become`, `v_wish`, `v_rack`, `v_budget`: genau eine Folie, ein Spruch, viele Dinge auf Weiß. Grund: auf dem eigenen Kanal kamen von Aug. bis Mitte Nov. 7 von 16 Einzelbildern über 4.000 Aufrufe, aber 0 von 11 Slideshows. Der Shop liegt als Handy (echter Screenshot) mit im Bild, die Adresse steht darunter; bei `v_budget` sind es echte Shop-Teile mit Preis. Texte: `V_PICS`, `V_BECOME`, `V_WISH`, `V_RACK`, `V_BUDGET` (mit `from`/`until` nur zu einer Jahreszeit). Anordnung: `OSLOT`. Die 3-Runden-Regel gilt hier nicht. „Zufall“: jeder zweite Post ist ein Einzelbild.
