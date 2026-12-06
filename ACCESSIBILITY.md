# Zpráva o přístupnosti

Stránka je vytvořená s ohledem na přístupnost podle WCAG 2.2 úrovně AA. Tento dokument popisuje, co je připravené v HTML a CSS. Samotný zdrojový kód ale nestačí k potvrzení úplné shody – stránku je potřeba také vyzkoušet v prohlížeči.

## Kontrola podle zadání

| Požadavek | Kde je splněn |
|---|---|
| Tabulka má popisek a záhlaví | Tabulka používá `caption`, `th scope="col"` a `th scope="row"`. |
| Správný jazyk dokumentu | HTML obsahuje `lang="cs"`. |
| Smysluplný titulek a viewport | V hlavičce je `title` a `meta name="viewport"`. |
| Jeden nadpis H1 a správné pořadí | Stránka má jeden `h1`, nadpisy sekcí `h2` a nadpisy projektů `h3`. |
| Sémantická struktura | Použity jsou prvky `header`, `nav`, `main`, `section`, `article` a `footer`. |
| Alternativní texty obrázků | Všechny tři obrázky mají popisný atribut `alt`. |
| Odkazy s jasným účelem | Navigace i odkazy mají srozumitelný text. |
| Ovládání klávesnicí | Stránka používá běžné HTML odkazy a obsahuje odkaz pro přeskočení na hlavní obsah. |
| Viditelné zaměření | Odkazy mají styl `:focus-visible` s viditelným obrysem. |
| Relativní jednotky | Velikosti textu a rozestupy jsou uvedeny převážně v `rem` a šířky v relativních jednotkách. |
| Mobil a zvětšení | Rozložení projektů se mění podle šířky okna a tabulka může zalamovat text. |
| Systémová nastavení | CSS reaguje na tmavý režim, vyšší kontrast, omezení pohybu, omezení průhlednosti a vynucené barvy. |

## Co je potřeba vyzkoušet před odevzdáním

1. Projít celou stránku klávesou `Tab` a ověřit, že je vždy vidět, který odkaz je právě vybraný.
2. Vyzkoušet odkaz „Přejít na obsah“.
3. Zmenšit okno prohlížeče na šířku 320 CSS pixelů a ověřit, že se neobjeví vodorovný posuvník.
4. Zvětšit stránku v prohlížeči na 200 % a zkontrolovat, že se text ani obsah nepřekrývají.
5. Vyzkoušet tmavý režim, vyšší kontrast, omezení pohybu, omezení průhlednosti a vynucené barvy v nastavení systému nebo v nástrojích pro vývojáře.
6. Spustit Lighthouse a WAVE a zapsat skutečné výsledky.

Úplné splnění WCAG 2.2 AA nelze potvrdit pouze kontrolou HTML a CSS. Výše uvedené ruční a automatické testy je nutné opravdu provést.

## Osobní údaje

Před zveřejněním nahraďte v `index.html` ukázkovou e-mailovou adresu `vas.email@example.com` svou skutečnou adresou.

## Výsledky automatických testů

### Lighthouse

- Testovaná kategorie: Accessibility.
- Výsledek: 95 bodů ze 100.
- Požadavek zadání: alespoň 95 bodů.
- Výsledek splňuje požadované minimum.

### WAVE

Při první kontrole WAVE nalezl čtyři chyby kontrastu v navigaci.

U jedné z kontrol byly naměřeny tyto hodnoty:

- Původní barva textu: `#93C5FD`.
- Barva pozadí: `#FFFFFF`.
- Naměřený kontrast: `1.8:1`.
- Požadovaný kontrast pro běžný text podle WCAG AA: `4.5:1`.

Barva odkazu byla následně změněna na `#0645ad` ve světlém režimu.

Opakovanou kontrolu WAVE po opravě je ještě potřeba provést.

## Nálezy a opravy

### Nález 1 – Nedostatečný kontrast odkazů

**Nástroj:** WAVE

**Problém:**

Odkazy v navigaci měly nedostatečný kontrast vůči bílému pozadí. Původní kontrast byl pouze 1.8:1.

**Oprava:**

V souboru `css/style.css` byla změněna barva proměnné `--odkaz` ve světlém režimu z `#93C5FD` na `#0645ad`.

**Opravný commit:** `0bbadb3`

**Stav:** Oprava provedena. Opakovaná kontrola ve WAVE zatím čeká na provedení.

### Nález 2 – Další zjištěný problém

Doplnit po skutečném testování stránky.

- Nástroj nebo způsob zjištění:
- Popis problému:
- Provedená oprava:
- Hash opravného commitu:

### Nález 3 – Další zjištěný problém

Doplnit po skutečném testování stránky.

- Nástroj nebo způsob zjištění:
- Popis problému:
- Provedená oprava:
- Hash opravného commitu:
