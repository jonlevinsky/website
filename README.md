<div align="center">

# Jan Levínský

### Cinematography · Photography · Visual storytelling

<p>
  <a href="https://levinskyj.art/"><strong>levinskyj.art</strong></a>
  ·
  <a href="https://www.instagram.com/levinskyj.cine/">Instagram</a>
  ·
  <a href="https://www.youtube.com/@LevinskyJ">YouTube</a>
</p>

<p>
  <img src="https://img.shields.io/badge/website-live-2c3e50?style=for-the-badge" alt="Website: live">
  <img src="https://img.shields.io/badge/stack-vanilla%20web-faf8f5?style=for-the-badge&labelColor=2c3e50" alt="Stack: vanilla web">
  <img src="https://img.shields.io/badge/design-film%20strip-c49d6a?style=for-the-badge" alt="Design: film strip">
</p>

</div>

> Portfolio, které zachází s webem jako s filmovým pásem. Každý snímek má vlastní rytmus, galerie dýchá v bento gridu a přechody mezi sekcemi působí jako střih mezi scénami.

<div align="center">

![Jan Levínský — portfolio](screenshots/homepage.png)

</div>

## O projektu

Osobní portfolio Jana Levínského pro prezentaci cinematografie, fotografie a vizuálních projektů. Web kombinuje teplou krémovou paletu, tmavě modrý akcent, přirozené poměry stran médií a výrazný motiv 35mm filmu.

Projekt je postavený jako lehký statický web bez frontendového frameworku a bez povinného buildu. Výsledkem je rychlá, přenositelná prezentace, kterou lze spustit přímo v prohlížeči nebo přes jednoduchý lokální server.

### Vizuální principy

| Filmový pás | Bento galerie | Přirozený pohyb |
| --- | --- | --- |
| Perforace a snímky vytvářejí vlastní vizuální jazyk. | Média zůstávají ve svých skutečných poměrech stran. | Filtrování a scroll používají plynulé, filmové přechody. |

## Co web umí

- **Filmové perforace** — procedurálně generovaná 35mm okénka podle poměru stran média.
- **Bento grid galerie** — responzivní rozložení bez nuceného cropování.
- **Plynulé filtrování** — FLIP přeskupení projektu při změně kategorie.
- **Detail projektu** — prezentace fotografií, videa a doprovodného obsahu.
- **Responzivní navigace** — mobilní hamburger menu, desktopový sidebar a ultra-wide layout.
- **Mikrointerakce** — scroll-trigger animace, hover stavy a jemná práce se zvukem.
- **LQIP loading** — rozostřené náhledy pro rychlejší první vykreslení.
- **Soukromé galerie** — klientské galerie s odděleným obsahem.
- **Fullscreen ambient režim** — dynamické barevné podsvícení podle videa.
- **Supabase integrace** — anonymní lajky a vybrané administrativní funkce.
- **SEO základ** — metadata, Open Graph, sitemap a `robots.txt`.
- **Přístupnost** — podpora `prefers-reduced-motion` a dotykových rozhraní.

## Náhledy

<table>
  <tr>
    <td width="50%"><strong>Homepage</strong><br><img src="screenshots/homepage-full.png" alt="Homepage portfolia"></td>
    <td width="50%"><strong>Bento galerie</strong><br><img src="screenshots/bento-gallery.png" alt="Bento galerie"></td>
  </tr>
  <tr>
    <td><strong>Detail projektu</strong><br><img src="screenshots/project-detail.png" alt="Detail projektu"></td>
    <td><strong>Mobilní verze</strong><br><img src="screenshots/homepage-mobile.png" alt="Mobilní verze portfolia"></td>
  </tr>
</table>

## Technologie

- HTML5, CSS3 a moderní vanilla JavaScript,
- GSAP, ScrollTrigger a Flip pro animace,
- Motion pro mikrointerakce,
- Supabase pro vybrané backendové funkce,
- Python pro lokální portfolio builder,
- žádný frontendový framework ani povinný build krok.

## Struktura projektu

```text
├── index.html                 # Hlavní portfolio a galerie
├── about.html                 # Stránka O mně
├── project.html               # Dynamický detail projektu
├── card.html                  # Digitální vizitka
├── contact.html               # Kontaktní stránka
├── style.css                  # Sdílené styly a layout
├── main.js                    # i18n, animace a filmové perforace
├── projects.json              # Data portfolio projektů
├── builder.py                 # Lokální editor projektů
├── media/                     # Fotografie, videa a logo
├── screenshots/               # Náhledy pro dokumentaci
└── secure-gallery/            # Soukromé klientské galerie
```

## Lokální spuštění

Pro rychlý náhled stačí otevřít `index.html`. Pro práci s daty a dynamickými funkcemi doporučuji lokální server:

```bash
python -m http.server 8000
```

Otevři [http://localhost:8000](http://localhost:8000).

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
