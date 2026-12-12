# Jan Levínský — Cinematography & Photography

> Osobní portfolio filmových a fotografických projektů, navržené jako živý filmový pás.

[![Live site](https://img.shields.io/badge/live-levinskyj.art-2c3e50?style=flat-square)](https://levinskyj.art/)
[![Instagram](https://img.shields.io/badge/Instagram-@levinskyj.cine-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/levinskyj.cine/)
[![YouTube](https://img.shields.io/badge/YouTube-@LevinskyJ-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@LevinskyJ)

## O projektu

Portfolio Jana Levínského pro prezentaci cinematografie, fotografie a osobních vizuálních projektů. Web pracuje s motivem 35mm filmu: snímky mají filmové perforace, galerie používá bento grid a přechody mezi sekcemi připomínají střih mezi scénami.

Projekt je postavený jako lehký statický web bez frameworku a bez buildu. Výsledkem je rychlá, snadno přenositelná prezentace, kterou lze spustit přímo v prohlížeči nebo přes jednoduchý lokální server.

## Co web umí

- responzivní portfolio od mobilu po ultra-wide obrazovky,
- bento grid galerie s přirozenými poměry stran,
- filtrování projektů s plynulým FLIP přeskupením,
- detail projektu s podporou fotografií i videa,
- 35mm perforace vykreslované podle poměru stran média,
- scroll-triggered animace a jemné mikrointerakce,
- automatický překlad vybraného obsahu do angličtiny,
- LQIP náhledy pro rychlejší první vykreslení galerie,
- soukromé klientské galerie,
- Supabase backend pro anonymní lajky a správu stavu,
- video fullscreen ambient režim s dynamickými barvami,
- Web Audio API zvuky pro vybrané interakce,
- SEO metadata, Open Graph, sitemap a robots.txt,
- podpora `prefers-reduced-motion`.

## Technologie

- HTML5, CSS3 a moderní vanilla JavaScript,
- GSAP, ScrollTrigger a Flip pro animace,
- Motion pro mikrointerakce,
- Supabase pro vybrané backendové funkce,
- Python pro lokální portfolio builder,
- žádný frontendový framework ani povinný build krok.

## Struktura projektu

| Cesta | Účel |
| --- | --- |
| `index.html` | Hlavní portfolio a galerie |
| `about.html` | Stránka O mně |
| `project.html` | Dynamický detail projektu |
| `card.html` | Digitální vizitka |
| `contact.html` | Kontaktní stránka |
| `style.css` | Sdílené styly a responzivní layout |
| `main.js` | Sdílená logika, i18n, animace a perforace |
| `projects.json` | Data portfolio projektů |
| `builder.py` | Lokální editor projektů |
| `media/` | Fotografie, videa, logo a náhledy |
| `screenshots/` | Screenshoty pro dokumentaci |
| `secure-gallery/` | Podpora soukromých klientských galerií |

## Lokální vývoj

Pro rychlý náhled stačí otevřít `index.html`. Pro práci s daty a dynamickými funkcemi použij lokální server:

```bash
python -m http.server 8000
```

Poté otevři [http://localhost:8000](http://localhost:8000).

### Portfolio builder

```bash
python builder.py
```

Builder spustí lokální administrační rozhraní na portu `8765`:

```text
http://localhost:8765
```

## Odkazy

- **Portfolio:** [levinskyj.art](https://levinskyj.art/)
- **Instagram:** [@levinskyj.cine](https://www.instagram.com/levinskyj.cine/)
- **YouTube:** [@LevinskyJ](https://www.youtube.com/@LevinskyJ)
- **GitHub:** [jonlevinsky](https://github.com/jonlevinsky)

## Licence

Fotografie, video, branding a obsah portfolia jsou chráněny autorskými právy. Zdrojový kód, média ani klientské galerie nejsou určeny k veřejnému přebírání bez souhlasu autora.
