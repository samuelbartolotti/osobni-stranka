# Osobní stránka

Jednostránkové osobní portfolio vytvořené v HTML a CSS. Stránka představuje moje záliby, dovednosti a kontakt. Používá responzivní rozvržení a reaguje na systémová nastavení uživatele.

## Nasazená verze

Moje osobní stránka je zveřejněná na GitHub Pages.

[Otevřít osobní stránku](https://samuelbartolotti.github.io/osobni-stranka/)

## Struktura projektu

- `index.html` – obsah a sémantická struktura stránky
- `css/style.css` – vzhled, responzivní rozvržení a media queries
- `ACCESSIBILITY.md` – zpráva o přístupnosti a kontrolní seznam WCAG 2.2 A/AA
- `.github/workflows/pages.yml` – automatické nasazení stránky pomocí GitHub Actions

Obrázky u zálib jsou načítány z Unsplash.

## Obsah stránky

Stránka obsahuje tyto sekce:

- O mně
- Moje záliby – šachy, fotbal a programování
- Dovednosti
- Kontakt

## Lokální spuštění

Otevřete soubor `index.html` v prohlížeči. Pro pohodlnější práci můžete ve Visual Studio Code použít rozšíření Live Server.

Pro správné načtení obrázků z Unsplash je potřeba připojení k internetu.

## GitHub Pages

Stránka je zveřejněna pomocí GitHub Pages a automaticky nasazována přes GitHub Actions.

Workflow je uložen v souboru `.github/workflows/pages.yml`. Při každém odeslání změn do větve `main` se automaticky spustí nasazení.

## Media rules

| Pravidlo       | Co se mění a proč                                                                                        |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| Šířka okna     | Pomocí tří media queries se mění rozložení navigace a zálib podle velikosti obrazovky.                   |
| Tmavý režim    | Pomocí prefers-color-scheme se barvy stránky přizpůsobují světlému nebo tmavému nastavení zařízení.      |
| Vyšší kontrast | Pomocí prefers-contrast se nastavují výraznější barvy, okraje a podtržené odkazy.                        |
| Omezený pohyb  | Pomocí prefers-reduced-motion se vypínají animace, přechody a plynulé rolování.                          |
| Průhlednost    | Pomocí prefers-reduced-transparency se průhledná pozadí nahrazují plnými barvami a vypíná se rozostření. |
| Vynucené barvy | Pomocí forced-colors se používají systémové barvy a zachovávají se viditelné okraje karet a fokus.       |

Stránka také ošetřuje kombinaci tmavého režimu a vyššího kontrastu. Při současném zapnutí obou nastavení používá černé pozadí a bílý text.

## Přístupnost

Stránka je vytvářena s ohledem na pravidla WCAG 2.2 úrovně AA.

Přehled použitých prvků, výsledky testování, nalezené problémy a jejich opravy jsou uvedeny v souboru `ACCESSIBILITY.md`.

Pro kontrolu přístupnosti byly použity nástroje Lighthouse a WAVE a také ruční testování stránky.
