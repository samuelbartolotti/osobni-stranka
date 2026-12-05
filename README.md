# Osobní stránka

Jednostránkové portfolio vytvořené v HTML a CSS. Stránka používá responzivní rozvržení a reaguje na systémové preference uživatele.

## Struktura

- `index.html` – obsah a sémantická struktura stránky
- `css/style.css` – vzhled, responzivní rozvržení a media queries
- `img/` – tři lokální SVG ilustrace projektů
- `ACCESSIBILITY.md` – zpráva o přístupnosti a kontrolní seznam WCAG 2.2 A/AA

## Před zveřejněním

V souboru `index.html` zkontrolujte jméno a nahraďte `vas.email@example.com` vlastní e-mailovou adresou. Texty projektů a dovedností upravte tak, aby popisovaly vaše skutečné zkušenosti. Ilustrace ve složce `img/` můžete ponechat nebo nahradit vlastními obrázky; při výměně zachovejte smysluplný alternativní text.

## Lokální spuštění

Otevřete `index.html` v prohlížeči. Pro běžnou statickou stránku není potřeba instalovat žádné závislosti ani spouštět build.

## Git – práce ve větvi

V existujícím klonu repozitáře nejprve zkontrolujte stav:

```bash
git status
git switch -c feature/pristupnost
```

Nahraďte starý `index.html`, přidejte složku `css/` a `img/` a soubor `ACCESSIBILITY.md`. Pokud v kořeni zůstane původní `style.css`, odstraňte ho, protože nová stránka načítá `css/style.css`.

Před commitem zkontrolujte změny:

```bash
git status
git diff
git add index.html css/style.css img ACCESSIBILITY.md README.md
git commit -m "feat: doplněn obsah osobní stránky"
git push -u origin feature/pristupnost
```

Na GitHubu vytvořte pull request, zkontrolujte změny a sloučte jej do `main`. Potom aktualizujte lokální větev:

```bash
git switch main
git pull
git branch -d feature/pristupnost
```

Požadavek zadání na nejméně 15 smysluplných commitů musí odpovídat skutečně odděleným krokům vývoje. Nevytvářejte prázdné nebo duplicitní commity jen kvůli počtu.

## GitHub Pages

V repozitáři otevřete **Settings → Pages**. Jako zdroj zvolte **Deploy from a branch**, větev `main` a složku `/(root)`, poté nastavení uložte. Po dokončení nasazení se adresa webu zobrazí na stránce Pages. Ověřte, že se načte úvodní stránka, CSS i všechny tři obrázky.

## Přístupnost

Přehled implementovaných postupů a kritérií WCAG 2.2 A/AA je v `ACCESSIBILITY.md`. Automatické audity Lighthouse a WAVE a ruční testy v cílovém prohlížeči je nutné skutečně spustit a jejich výsledky do zprávy doplnit.

## Media rules

| Pravidlo       | Co se mění a proč                                                                                     |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| Šířka okna     | Pomocí tří media queries se mění rozložení navigace a zálib podle velikosti obrazovky.                |
| Omezený pohyb  | Pomocí prefers-reduced-motion se vypnou animace, přechody a plynulé rolování.                         |
| Průhlednost    | Pomocí prefers-reduced-transparency se průhledná pozadí nahradí plnými barvami a vypne se rozostření. |
| Vynucené barvy | Pomocí forced-colors se používají systémové barvy a zachovávají se viditelné okraje karet a fokus.    |

Stránka také ošetřuje kombinaci tmavého režimu a vyššího kontrastu.
Při současném zapnutí obou nastavení používá černé pozadí a bílý text.
