# Zpráva o přístupnosti

Osobní stránka je vytvořená v HTML a CSS s ohledem na přístupnost podle WCAG 2.2 úrovně AA. Tento dokument zaznamenává použité prvky, výsledky provedených testů a kontrolu kritérií úrovně A a AA.

Tato zpráva je vlastní kontrola projektu, nikoli nezávislý certifikát shody. Stav každého kritéria musí odpovídat skutečnému stavu zveřejněné verze stránky.

## Kontrola podle zadání

| Požadavek                        | Kde je splněn                                                                                                                                                     |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tabulka má popisek a záhlaví     | Tabulka používá `caption`, `th scope="col"` a `th scope="row"`.                                                                                                   |
| Správný jazyk dokumentu          | HTML obsahuje `lang="cs"`.                                                                                                                                        |
| Titulek a viewport               | Titulek je `Samuel Bartolotti – osobní stránka`. Dokument obsahuje `meta name="viewport"`.                                                                        |
| Jeden nadpis H1 a správné pořadí | Stránka má jeden `h1`, nadpisy sekcí `h2` a nadpisy zálib `h3`.                                                                                                   |
| Sémantická struktura             | Použity jsou prvky `header`, `nav`, `main`, `section`, `article` a `footer`.                                                                                      |
| Alternativní texty obrázků       | Všechny tři obrázky mají popisný atribut `alt`.                                                                                                                   |
| Odkazy s jasným účelem           | Navigace i e-mailový odkaz mají srozumitelný text.                                                                                                                |
| Ovládání klávesnicí              | Stránku lze ovládat pomocí `Tab`, `Shift + Tab` a `Enter`.                                                                                                        |
| Viditelné zaměření               | Odkazy mají styl `:focus-visible` s viditelným obrysem. Skip link se zobrazí při zaměření.                                                                        |
| Relativní jednotky               | Velikosti textu a rozestupy jsou převážně v `rem`; responzivní pravidla používají `em` a `rem`.                                                                   |
| Mobil a zvětšení                 | Rozložení zálib se mění podle šířky okna a tabulka používá zalamování dlouhého textu.                                                                             |
| Systémová nastavení              | CSS reaguje na tmavý režim, vyšší kontrast, omezení pohybu, omezení průhlednosti a vynucené barvy. Ošetřena je také kombinace tmavého režimu a vyššího kontrastu. |

## Výsledky automatických testů

### Lighthouse

- Testovaná kategorie: Accessibility.
- Výsledek: 95 bodů ze 100.
- Požadavek zadání: alespoň 95 bodů.
- Výsledek splňuje požadované minimum.

Při první kontrole Lighthouse upozornil na nedostatečný kontrast. Barva navigačních odkazů byla následně opravena.

### WAVE

Při první kontrole WAVE byly nalezeny čtyři chyby kontrastu v hlavní navigaci.

Všechny čtyři odkazy měly stejné původní barvy:

- Původní barva textu: `#93C5FD`.
- Barva pozadí: `#FFFFFF`.
- Původní kontrast: `1.8:1`.
- Minimální kontrast běžného textu podle WCAG AA: `4.5:1`.

Barva odkazů ve světlém režimu byla změněna na `#0645ad`.

Při následné kontrole jednotlivých čtyř odkazů WAVE ukázal:

- Barva textu: `#0645ad`.
- Barva pozadí: `#FFFFFF`.
- Výsledný kontrast: `8.59:1`.
- WCAG AA: Pass.
- WCAG AAA: Pass.

Všechny čtyři kontrolované odkazy tedy splňují požadovaný kontrast.

### W3C HTML Validator

HTML bylo kontrolováno pomocí W3C Validatoru. Při kontrole byly nalezeny nedostatky v HTML.

Následně byl upraven soubor `index.html`:

- Byl doplněn správný titulek stránky.
- Byl opraven e-mailový odkaz.
- Bylo doplněno správné jméno do patičky.
- Bylo upraveno formátování HTML.

Opravy jsou zaznamenány v commitu `0449e25`.

## Ruční testování

Při kontrole stránky byly prověřeny následující oblasti:

1. Ovládání stránky pouze klávesnicí pomocí `Tab`, `Shift + Tab` a `Enter`.
2. Odkaz „Přejít na obsah“ a jeho zobrazení při zaměření klávesnicí.
3. Zobrazení stránky při šířce 320 CSS pixelů.
4. Zvětšení stránky v prohlížeči na 200 % a 400 %.
5. Zvětšené řádkování, mezery mezi písmeny a mezery mezi slovy.
6. Čtečka obrazovky NVDA, zejména úvodní část stránky a tabulka.
7. Všechna povinná nastavení media rules a kombinace tmavého režimu s vyšším kontrastem v DevTools.

Při změně zdrojového kódu je potřeba příslušné testy zopakovat.

## Kontrola kritérií WCAG 2.2 úrovně A a AA

Stránka byla posuzována podle kritérií WCAG 2.2. V následujících tabulkách je uvedeno všech 55 kritérií úrovně A a AA.

Kritérium 4.1.1 Parsing není zahrnuto, protože bylo ve WCAG 2.2 odstraněno.

Použité stavy:

- **Splněno** – kritérium je splněno podle zdrojového kódu nebo provedeného testu.
- **Nevztahuje se** – stránka neobsahuje funkci nebo typ obsahu, na který se kritérium vztahuje.
- **Nesplněno** – ve stránce je známý nedostatek, který je potřeba opravit.

### 1. Vnímatelnost

| Kritérium                                                  | Úroveň | Stav a zdůvodnění                                                                                     |
| ---------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------------------------- |
| 1.1.1 Netextový obsah                                      | A      | **Splněno** – všechny tři obrázky zálib mají popisný atribut `alt`.                                   |
| 1.2.1 Pouze zvukový a pouze obrazový záznam (předtočený)   | A      | **Nevztahuje se** – stránka neobsahuje předtočený zvuk ani video.                                     |
| 1.2.2 Titulky (předtočené)                                 | A      | **Nevztahuje se** – stránka neobsahuje video se zvukem.                                               |
| 1.2.3 Zvukový popis nebo mediální alternativa (předtočené) | A      | **Nevztahuje se** – stránka neobsahuje předtočené video.                                              |
| 1.2.4 Titulky (živé)                                       | AA     | **Nevztahuje se** – stránka neobsahuje živé vysílání.                                                 |
| 1.2.5 Zvukový popis (předtočený)                           | AA     | **Nevztahuje se** – stránka neobsahuje předtočené video.                                              |
| 1.3.1 Informace a vztahy                                   | A      | **Splněno** – obsah používá nadpisy, seznam navigace, sekce, články a tabulku se správnými záhlavími. |
| 1.3.2 Srozumitelné pořadí                                  | A      | **Splněno** – pořadí obsahu v HTML odpovídá logickému pořadí čtení stránky.                           |
| 1.3.3 Vlastnosti na základě smyslového vjemu               | A      | **Splněno** – pokyny a názvy sekcí nejsou založeny pouze na barvě, tvaru nebo poloze.                 |
| 1.3.4 Orientace                                            | AA     | **Splněno** – stránka nezamyká orientaci zařízení a používá responzivní rozvržení.                    |
| 1.3.5 Určení účelu vstupu                                  | AA     | **Nevztahuje se** – stránka neobsahuje formulářová pole pro osobní údaje.                             |
| 1.4.1 Použití barev                                        | A      | **Splněno** – význam navigace a obsahu není sdělován pouze barvou.                                    |
| 1.4.2 Ovládání zvuku                                       | A      | **Nevztahuje se** – stránka nepřehrává zvuk.                                                          |
| 1.4.3 Kontrast (minimální)                                 | AA     | **Splněno** – čtyři navigační odkazy mají po opravě kontrast 8.59:1 na bílém pozadí.                  |
| 1.4.4 Změna velikosti textu                                | AA     | **Splněno** – stránka byla testována při zvětšení na 200 % a 400 %.                                   |
| 1.4.5 Obrázky textu                                        | AA     | **Splněno** – fotografie zálib nejsou použity jako náhrada běžného textového obsahu.                  |
| 1.4.10 Reflow                                              | AA     | **Splněno** – rozložení se přizpůsobuje menším displejům a zvětšení stránky.                          |
| 1.4.11 Kontrast netextových prvků                          | AA     | **Splněno** – karty a buňky tabulky mají viditelné okraje a odkazy mají viditelný fokus.              |
| 1.4.12 Rozestupy textu                                     | AA     | **Splněno** – byla vyzkoušena změna řádkování a rozestupů textu bez ztráty obsahu.                    |
| 1.4.13 Obsah při najetí nebo zaměření                      | AA     | **Nevztahuje se** – stránka nezobrazuje dodatečný informační obsah pouze při najetí nebo zaměření.    |

### 2. Ovladatelnost

| Kritérium                             | Úroveň | Stav a zdůvodnění                                                                                  |
| ------------------------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| 2.1.1 Klávesnice                      | A      | **Splněno** – navigační a e-mailové odkazy lze ovládat pomocí klávesnice.                          |
| 2.1.2 Bez pasti na klávesnici         | A      | **Splněno** – stránka neobsahuje prvky, které by mohly uživatele uvěznit při ovládání klávesnicí.  |
| 2.1.4 Klávesové zkratky tvořené znaky | A      | **Nevztahuje se** – stránka nedefinuje vlastní jednoznakové klávesové zkratky.                     |
| 2.2.1 Nastavitelné časování           | A      | **Nevztahuje se** – stránka neobsahuje časové limity ani úkoly s odpočtem.                         |
| 2.2.2 Pozastavení, zastavení, skrytí  | A      | **Nevztahuje se** – stránka neobsahuje automaticky se pohybující nebo samoobnovující obsah.        |
| 2.3.1 Tři záblesky nebo méně          | A      | **Splněno** – stránka neobsahuje blikající obsah ani záblesky.                                     |
| 2.4.1 Přeskočení bloků                | A      | **Splněno** – na začátku stránky je odkaz „Přejít na obsah“ vedoucí na `#obsah`.                   |
| 2.4.2 Titulek stránky                 | A      | **Splněno** – titulek byl opraven na `Samuel Bartolotti – osobní stránka`.                         |
| 2.4.3 Pořadí fokusu                   | A      | **Splněno** – pořadí zaměření odpovídá přirozenému pořadí prvků v HTML.                            |
| 2.4.4 Účel odkazu (v kontextu)        | A      | **Splněno** – navigační odkazy a e-mailový odkaz mají srozumitelný text.                           |
| 2.4.5 Více způsobů                    | AA     | **Nevztahuje se** – projekt obsahuje jednu jednostránkovou stránku.                                |
| 2.4.6 Nadpisy a popisky               | AA     | **Splněno** – nadpisy jasně popisují obsah jednotlivých sekcí.                                     |
| 2.4.7 Viditelný fokus                 | AA     | **Splněno** – odkazy mají viditelný obrys pomocí `:focus-visible`.                                 |
| 2.4.11 Fokus není zakrytý (minimální) | AA     | **Splněno** – stránka nemá pevně ani lepivě ukotvenou hlavičku, která by zakrývala zaměřený prvek. |
| 2.5.1 Gesta ukazatele                 | A      | **Nevztahuje se** – stránka neobsahuje funkce ovládané složitými nebo vícedotykovými gesty.        |
| 2.5.2 Zrušení ukazatele               | A      | **Splněno** – stránka používá běžné HTML odkazy.                                                   |
| 2.5.3 Popisek v názvu                 | A      | **Splněno** – přístupné názvy odkazů odpovídají jejich viditelným textům.                          |
| 2.5.4 Ovládání pohybem                | A      | **Nevztahuje se** – funkce stránky nejsou ovládány pohybem zařízení.                               |
| 2.5.7 Tažení                          | AA     | **Nevztahuje se** – stránka neobsahuje funkce ovládané tažením.                                    |
| 2.5.8 Velikost cíle (minimální)       | AA     | **Splněno** – navigační odkazy mají vnitřní odsazení a dostatečnou plochu pro kliknutí.            |

### 3. Srozumitelnost

| Kritérium                                           | Úroveň | Stav a zdůvodnění                                                                                                |
| --------------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------- |
| 3.1.1 Jazyk stránky                                 | A      | **Splněno** – kořenový prvek HTML obsahuje `lang="cs"`.                                                          |
| 3.1.2 Jazyk částí                                   | AA     | **Splněno** – obsah stránky je v češtině a neobsahuje delší cizojazyčné části vyžadující samostatné označení.    |
| 3.2.1 Při zaměření                                  | A      | **Splněno** – zaměření odkazu nemění obsah stránky ani nepřesměrovává uživatele.                                 |
| 3.2.2 Při zadání                                    | A      | **Nevztahuje se** – stránka neobsahuje formulářová pole ani jiné vstupy uživatele.                               |
| 3.2.3 Konzistentní navigace                         | AA     | **Splněno** – hlavní navigace používá stále stejné pořadí položek.                                               |
| 3.2.4 Konzistentní identifikace                     | AA     | **Splněno** – odkazy a jejich textové názvy jsou používány konzistentně.                                         |
| 3.2.6 Konzistentní nápověda                         | A      | **Nevztahuje se** – stránka neobsahuje samostatný mechanismus nápovědy nebo podpory opakovaný na více stránkách. |
| 3.3.1 Identifikace chyb                             | A      | **Nevztahuje se** – stránka neobsahuje formulář ani pole pro zadávání údajů.                                     |
| 3.3.2 Popisky nebo pokyny                           | A      | **Nevztahuje se** – stránka neobsahuje formulářová pole.                                                         |
| 3.3.3 Návrhy na opravu chyby                        | AA     | **Nevztahuje se** – stránka neobsahuje formulářové ovládací prvky ani ověřování vstupních údajů.                 |
| 3.3.4 Předcházení chybám (právní, finanční, datové) | AA     | **Nevztahuje se** – stránka neprovádí právní, finanční ani jiné datové transakce.                                |
| 3.3.7 Opakované zadávání                            | A      | **Nevztahuje se** – stránka neobsahuje vícekrokový proces ani opakované zadávání stejných údajů.                 |
| 3.3.8 Přístupné ověření (minimální)                 | AA     | **Nevztahuje se** – stránka neobsahuje přihlášení ani ověřování uživatele.                                       |

### 4. Robustnost

| Kritérium                  | Úroveň | Stav a zdůvodnění                                                                                                 |
| -------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------- |
| 4.1.2 Název, role, hodnota | A      | **Splněno** – stránka používá nativní HTML odkazy a sémantické prvky. Hlavní navigace má označení `aria-label`.   |
| 4.1.3 Stavové zprávy       | AA     | **Nevztahuje se** – stránka nezobrazuje dynamické stavové zprávy, které by bylo nutné oznamovat čtečce obrazovky. |

## Nová kritéria WCAG 2.2

Následujících šest kritérií bylo přidáno ve verzi WCAG 2.2.

| Kritérium                             | Úroveň | Stav a zdůvodnění                                                                                       |
| ------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------- |
| 2.4.11 Fokus není zakrytý (minimální) | AA     | **Splněno** – stránka nemá pevně ani lepivě ukotvené prvky, které by mohly zaměřený prvek zcela zakrýt. |
| 2.5.7 Tažení                          | AA     | **Nevztahuje se** – stránka neobsahuje funkce ovládané tažením.                                         |
| 2.5.8 Velikost cíle (minimální)       | AA     | **Splněno** – navigační odkazy mají vnitřní odsazení a dostatečnou plochu pro kliknutí.                 |
| 3.2.6 Konzistentní nápověda           | A      | **Nevztahuje se** – stránka neposkytuje mechanismus nápovědy ani podpory.                               |
| 3.3.7 Opakované zadávání              | A      | **Nevztahuje se** – stránka neobsahuje vícekrokový formulář ani opakované zadávání údajů.               |
| 3.3.8 Přístupné ověření (minimální)   | AA     | **Nevztahuje se** – stránka neobsahuje přihlašování ani ověřovací proces.                               |

## Nálezy a opravy

### Nález 1 – Nedostatečný kontrast odkazů

- **Nástroj:** WAVE.
- **Problém:** Čtyři odkazy v navigaci měly barvu textu `#93C5FD` na bílém pozadí `#FFFFFF` a kontrast pouze `1.8:1`.
- **Oprava:** Proměnná `--odkaz` ve světlém režimu byla změněna na `#0645ad`.
- **Výsledek opakované kontroly:** Všechny čtyři odkazy mají kontrast `8.59:1`.
- **WCAG AA:** Pass.
- **WCAG AAA:** Pass.
- **Opravný commit:** `0bbadb3`.
- **Stav:** Splněno.

### Nález 2 – Nedokončené osobní údaje v HTML

- **Způsob zjištění:** Kontrola souboru `index.html` a HTML validátorem.
- **Problém:** Stránka obsahovala obecný titulek, nevyplněný odkaz `mailto:` a obecné jméno v patičce.
- **Oprava:** Titulek byl změněn na `Samuel Bartolotti – osobní stránka`, e-mailový odkaz byl opraven na `bartolotti@spsejecna.cz` a do patičky bylo doplněno skutečné jméno.
- **Opravný commit:** `0449e25`.
- **Stav:** Splněno.

### Nález 3 – Chybějící samostatné pravidlo vyššího kontrastu

- **Způsob zjištění:** Kontrola souboru `css/style.css` podle zadání.
- **Problém:** Chybělo samostatné pravidlo `prefers-contrast: more` a v tmavém režimu nebyla nastavena vlastnost `color-scheme: dark`.
- **Oprava:** Bylo přidáno samostatné media query pro vyšší kontrast a nastavení `color-scheme: dark` do tmavého režimu.
- **Opravný commit:** `ea819a8`.
- **Stav:** Opraveno v CSS. Po opravě je potřeba znovu ověřit kombinaci nastavení v DevTools.

## Použitá nastavení CSS

V projektu jsou použita následující media rules:

| Media rule                     | Účel                                                 |
| ------------------------------ | ---------------------------------------------------- |
| `min-width`                    | Přizpůsobení rozložení šířce obrazovky.              |
| `prefers-color-scheme`         | Přepínání světlého a tmavého režimu.                 |
| `prefers-contrast`             | Přizpůsobení vyššímu kontrastu.                      |
| `prefers-reduced-motion`       | Omezení animací a přechodů.                          |
| `prefers-reduced-transparency` | Nahrazení průhledných pozadí plnými barvami.         |
| `forced-colors`                | Přizpůsobení systémovým vynuceným barvám.            |
| Kombinace dvou nastavení       | Současné použití tmavého režimu a vyššího kontrastu. |

## Osobní údaje

Osobní údaje v HTML byly upraveny:

- Jméno: Samuel Bartolotti.
- Titulek: Samuel Bartolotti – osobní stránka.
- E-mail: bartolotti@spsejecna.cz.

E-mailový odkaz používá odpovídající adresu v `mailto:`.

## Závěrečné shrnutí

- Lighthouse Accessibility: 95/100, což splňuje požadované minimum 95 bodů.
- Čtyři navigační odkazy dosahují po opravě kontrastu 8.59:1 a splňují WCAG AA i AAA.
- HTML obsahuje správný jazyk, titulek, sémantickou strukturu a obrázky s alternativními texty.
- Tabulka používá `caption` a správně označené záhlaví.
- Stránka obsahuje skip link a viditelný fokus.
- Projekt používá všech šest požadovaných media rules a jejich kombinaci.
- Byly zaznamenány tři nálezy a jejich opravné commity: `0bbadb3`, `0449e25` a `ea819a8`.

Tato zpráva představuje vlastní kontrolu projektu. Výsledek neznamená nezávislé potvrzení úplné shody se všemi kritérii WCAG 2.2 AA. Před odevzdáním je potřeba ověřit také aktuální zveřejněnou verzi stránky a konečný souhrn WAVE, zejména zda neobsahuje žádné Errors ani Contrast Errors.

## Zdroje

- [WCAG 2.2 – oficiální specifikace W3C](https://www.w3.org/TR/WCAG22/)
- [W3C WAI – nové požadavky WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)
