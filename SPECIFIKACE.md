# Termínnátor – plánovač úkolů a termínů

## 1. Funkční specifikace

Termínnátor je pro každého, kdo si chce hlídat důležité termíny na jednom místě. Můžu v něm plánovat třeba stěhování, výlet nebo práci na projektu. Myšlenka vznikla tak, že jsme teď nově tři referenti v kulturní komisi naší obce a většinu věcí řešíme hlavně přes WhatsApp a je to hrozně nepřehledné v tom, co už je udělané, co se má zařídit, co termínově hoří a prostor pro nové nápady a dostupné např. cloudové aplikace na to co potřebujeme nestačí např. obyčejný Google kalendář.

### Co aplikace umí

| Funkce | Jak funguje |
| --- | --- |
| Přidat složku | Napíšu název složky. Když vyberu nadřazenou složku, vznikne v ní podsložka. Složky na stejném místě nesmějí mít stejný název, i kdyby se lišily velkými písmeny. |
| Přejmenovat složku | Vyberu složku a kliknu na **Přejmenovat složku**. Změní se její název a cesty k podsložkám. Úkoly a podsložky zůstanou ve stejné složce. Pro nový název platí stejná pravidla jako při přidání složky. |
| Přidat nebo upravit úkol | Zadám název, složku a termín. Můžu připojit poznámku, třeba co mám připravit. Přes **Upravit** můžu poznámku doplnit později, změnit termín nebo přesunout úkol jinam. |
| Zobrazit, kam úkol patří | Úkoly jsou pod nadpisy složek a podsložek, například **Domov / Stěhování**. Když vyberu složku, vidím její úkoly i podsložky. Přes **Všechny úkoly** se vrátím k celému plánu. |
| Zobrazit zbývající čas | U každého úkolu vidím datum a údaj jako **Zbývají 2 dny**, **Dnes** nebo **Po termínu o 1 den**. Počítají se kalendářní dny podle místního data. U hotového úkolu se místo odpočtu zobrazí **Hotovo**. |
| Označit úkol jako hotový | Zaškrtnu políčko u úkolu. Jakmile se změna uloží, zelená fajfka u názvu se krátce zvětší a vrátí se na běžnou velikost. Pokud mám v systému zapnuté omezení pohybu, zobrazí se statická fajfka. Když zaškrtnutí zruším, úkol se vrátí mezi otevřené. |
| Seřadit úkoly a složky | Úkoly v každé složce se zobrazují podle data od nejdřívějšího termínu. Složky se na každé úrovni řadí podle nejdřívějšího otevřeného termínu ve složce nebo v jejích podsložkách. Při stejném termínu rozhoduje název složky. Složky bez otevřeného úkolu jsou na konci podle abecedy. |
| Smazat úkol | U úkolu kliknu na **Smazat** a smazání potvrdím. |
| Zobrazit postup | Přehled ukazuje například „1 z 3 hotovo“. Počítají se všechny úkoly v zobrazeném výběru. |
| Zapamatovat si plán | Složky, úkoly i poznámky zůstanou v prohlížeči po obnovení stránky. Plán se váže na stejnou adresu webu a stejný profil prohlížeče. |
| Exportovat plán | Tlačítkem **Exportovat plán** stáhnu soubor JSON se složkami, podsložkami a všemi úkoly včetně jejich termínů, poznámek a stavu. |
| Importovat plán | Tlačítkem **Importovat plán** vyberu soubor. Aplikace zkontroluje jeho formát a po mém potvrzení jím nahradí aktuální plán. Pokud soubor není platný nebo import zruším, původní plán zůstane. |

### Konceptuální datový model

- **Složka** má název. Může být v hlavní nabídce nebo uvnitř jedné nadřazené složky. Může obsahovat libovolný počet podsložek a úkolů.
- **Úkol** patří právě do jedné složky. Má název, termín, informaci, jestli je hotový, a volitelnou poznámku. Například „Objednat dodávku“ může být ve složce „Stěhování“, která patří do složky „Domov“.

### Uživatelské role a oprávnění

Aplikace má jednu roli, **uživatele plánu**. Může zakládat a přejmenovávat složky a podsložky, prohlížet plán, přidávat a upravovat úkoly, měnit jejich stav a mazat je. Může si také stáhnout a obnovit zálohu. K otevření aplikace nepotřebuje účet. Každý profil prohlížeče má vlastní uložený plán. Mazání složek a sdílení plánu mezi lidmi zůstává mimo rozsah této verze.

### Grafické rozhraní

- **Horní lišta** má tlačítka pro export a import celého plánu.
- **Přehled** ukazuje zvolenou složku a počet hotových úkolů z právě zobrazeného výběru.
- **Složky** jsou zobrazené jako seznam s odsazenými podsložkami. Kliknutím vyberu složku a můžu ji přejmenovat.
- **Seznam úkolů** ukazuje nadpisy složek a odsazené podsložky. U složky s otevřenými úkoly vidím její nejbližší termín. U úkolu vidím datum, odpočet a případnou poznámku. U řádku jsou ovládací prvky pro dokončení, úpravu a smazání.
- **Formuláře** slouží k přidání složky a přidání nebo úpravě úkolu. Pro první úkol si nejdřív vytvořím složku. Na úzké obrazovce se části zobrazují pod sebou.

## 2. Technická specifikace

### Logický datový model

Plán má dvě pole objektů, `folders` a `tasks`. Společně se ukládají ve formátu JSON do prohlížeče. Vlastní třídy, metody a pomocné funkce v kódu mají české názvy bez diakritiky. Názvy polí v JSON zůstávají stejné, aby šly otevřít i dříve uložené plány a zálohy.

| Pole v plánu | Údaj | Datový typ a význam |
| --- | --- | --- |
| `folders` | `id` | Řetězec. Jedinečný identifikátor složky (primární klíč). |
| `folders` | `name` | Řetězec. Název složky o délce 1 až 40 znaků. |
| `folders` | `parentId` | Řetězec s identifikátorem nadřazené složky (`folders.id`). U hlavní složky má hodnotu `null`. |
| `tasks` | `id` | Řetězec. Jedinečný identifikátor úkolu (primární klíč). |
| `tasks` | `folderId` | Řetězec s identifikátorem složky z `folders.id` (cizí klíč). |
| `tasks` | `title` | Řetězec. Název úkolu o délce 1 až 100 znaků. |
| `tasks` | `dueDate` | Řetězec. Datum ve formátu RRRR-MM-DD. |
| `tasks` | `done` | Logická hodnota. `true` znamená hotovo, `false` otevřeno. |
| `tasks` | `note` | Řetězec. Poznámka o délce nejvýše 400 znaků. Může být prázdná. |

Podsložka „Stěhování“ má v `parentId` uložené `id` složky „Domov“. Úkol „Objednat dodávku“ má ve `folderId` uložené `id` složky „Stěhování“. Díky tomu aplikace umí ukázat cestu **Domov / Stěhování** při výběru složky nebo ve formuláři a najít úkol i při výběru složky „Domov“.

### Architektura a použité technologie

Termínnátor má jednu stránku napsanou v HTML, CSS a JavaScriptu bez dalších knihoven. Hosting přes HTTPS zpřístupní soubory. Prohlížeč čte formuláře, počítá dny do termínu, vykresluje změny a ukládá plán. Data z formulářů se neposílají na server. Vymazáním dat webu v prohlížeči se smaže i uložený plán.

| Soubor | Technologie a úloha |
| --- | --- |
| `index.html` | HTML5. Obsahuje přehled, panel složek, formuláře a šablony pro složky a řádky úkolů. Ukazatel postupu používá prvek `progress`. |
| `styles.css` | CSS. Určuje vzhled, odsazení podsložek, rozložení pomocí Gridu a Flexboxu a krátkou animaci fajfky. |
| `js/aplikace.mjs` | Reaguje na kliknutí, čte údaje z formulářů a předává je plánu k uložení. |
| `js/prehled.mjs` | Zobrazuje složky, úkoly, odpočet a počet hotových úkolů. |
| `js/plan.mjs` | Obsahuje třídu plánu a výpočet rozdílu mezi dvěma kalendářními dny. |
| `js/uloziste.mjs` | Ukládá a načítá JSON přes `localStorage`. Při načtení starší verze převede předměty na složky a ponechá jim úkoly. |

### Třídy a jejich metody

| Třída | Metoda | Co dělá |
| --- | --- | --- |
| `PlanUkolu` | `pridejSlozku()` | Zkontroluje název a přidá složku do zvolené části stromu. |
| `PlanUkolu` | `prejmenujSlozku()` | Zkontroluje nový název a upraví jen název složky. Vazby mezi složkou, podsložkami a úkoly používají identifikátory. |
| `PlanUkolu` | `pridejUkol()`, `upravUkol()` | Zkontrolují údaje a uloží nový úkol nebo upraví existující. |
| `PlanUkolu` | `cestaSlozky()` | Podle nadřazených složek sestaví cestu od hlavní složky až k vybrané podsložce. |
| `PlanUkolu` | `seznamUkolu()` | Vrátí úkoly seřazené podle data. Při výběru složky zahrne i její podsložky. |
| `PlanUkolu` | `stromSlozek()` | Sestaví strom složek a přiřadí jim úkoly. Pro každou složku najde nejdřívější otevřený termín mezi vlastními úkoly a úkoly v podsložkách. Podle něj seřadí složky na stejné úrovni. |
| `PlanUkolu` | `prepniSplneniUkolu()`, `smazUkol()` | Přepne stav nebo odebere úkol podle identifikátoru. |
| `UlozistePlanu` | `nacti()`, `uloz()` | Načtou a uloží plán v prohlížeči. |
| `UlozistePlanu` | `vytvorZalohu()`, `nactiZalohu()` | Převedou celý plán na text ve formátu JSON nebo ho z tohoto textu načtou. Při načtení kontrolují složky, úkoly a jejich vazby. |

Při změně úkolu nebo složky se nejdřív upraví kopie plánu. Po úspěšném zápisu do `localStorage` se podle ní obnoví přehled. Při chybě stránka ukáže hlášení a ponechá dosavadní plán. Při zobrazení přehledu JavaScript zkopíruje připravené HTML šablony a doplní je údaji ze složek a úkolů.

Po označení úkolu jako hotového a úspěšném uložení přidá JavaScript k jeho řádku třídu `prave-splneno`. CSS spustí krátkou animaci zelené fajfky. Pravidlo `prefers-reduced-motion` ji při omezení pohybu vypne. Odezva je vizuální a bez zvuku.

Při exportu JavaScript vytvoří ze zálohy soubor pomocí `Blob`. Při importu prohlížeč přečte text vybraného souboru. Aplikace ověří například jedinečnost identifikátorů, platné termíny a to, že každá podsložka patří do existující větve a každý úkol do existující složky. Soubor se zpracuje v prohlížeči.

Vývoj aplikace a specifikace je zaznamenaný v Gitu. Pro web je možné využít statický hosting, například GitHub Pages.

### Příklad přidání úkolu

Když kliknu na **Uložit úkol**, soubor `aplikace.mjs` přečte název, složku, termín a poznámku z formuláře. Metoda `pridejUkol()` v `plan.mjs` zkontroluje údaje a přidá úkol do plánu. Metoda `uloz()` v `uloziste.mjs` zapíše plán do prohlížeče. Nakonec `prehled.mjs` zobrazí nový úkol ve správné složce.

### Jak ověřit, že aplikace funguje

1. Vytvořím složku „Domov“ a v ní podsložku „Stěhování“. Přidám do ní úkol s termínem a poznámkou.
2. Přidám úkol i do jiné hlavní složky. Ve **Všech úkolech** zkontroluju pořadí složek podle nejbližšího termínu, i když je tento termín až v podsložce.
3. Nastavím termín na dnešek, zítřek a včerejšek a zkontroluju odpovídající text. Označím úkol s nejbližším termínem jako hotový a ověřím změnu postupu i pořadí složek.
4. Upravím poznámku a přesunu úkol do jiné složky. Obnovím stránku a ověřím, že se změna zachovala.
5. U úkolu kliknu na **Smazat**. Nejprve smazání zruším, potom ho potvrdím a ověřím, že úkol zmizel.
6. Přejmenuju „Domov“ na „Nový byt“ a ověřím, že se nový název ukáže v přehledu i po obnovení. Zkontroluju také, že podsložka „Stěhování“ i její úkoly zůstaly ve stejné větvi.
7. Zaškrtnu otevřený úkol a zkontroluju krátkou animaci fajfky. Po obnovení stránky je fajfka vidět bez animace.
8. Stáhnu zálohu, změním plán a zálohu načtu zpět. Po potvrzení ověřím obnovení složek, poznámek, termínů a stavu úkolů. Pak zkusím načíst soubor s chybou a zkontroluju, že plán zůstal stejný.

## 3. Možné rozšíření

V další verzi bych mohla přidat tlačítko **Sdílet plán**. Plán se složkami, úkoly a poznámkami by se uložil na server. Pro každý uložený plán bych pak mohla vytvořit dva odkazy:

- **Odkaz pro čtenáře** dovolí otevřít a prohlížet plán i na jiném zařízení.
- **Odkaz pro editora** dovolí plán prohlížet a upravovat. Editor může třeba změnit termín nebo doplnit poznámku. Změny se uloží na server a čtenář je uvidí, až si plán znovu otevře nebo obnoví stránku.

Prohlížeč by dál zobrazoval plán a počítal dny do termínu. Server by uchovával sdílený plán a podle použitého odkazu by rozhodl, jestli může uživatel ukládat změny. V zápočtové verzi se plán ukládá do prohlížeče.
