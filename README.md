# Office Workflow Management

## Irodai munkafolyamat-kezelő alkalmazás

Az **Office Workflow Management** egy Python és Tkinter alapú asztali alkalmazás irodai feladatok rögzítésére, ügyintézőkhöz rendelésére, határidők követésére és a teljesített feladatok összesítésére. Az alkalmazás jelenlegi adattárolója egy Excel-munkafüzet.

## A projekt háttere

Az alkalmazás funkciói egy valós adminisztratív feladat és az ahhoz kapcsolódó munkafolyamatok elemzése alapján alakultak ki. A működés kialakításának alapját tényleges munkaszervezési igények, a feladatkezelés lépései, a határidők követése és az elvégzett munka áttekintésének szempontjai adták.

A nyilvánosan bemutatott változatban a konkrét feladatok, az adatok és egyes megnevezések módosított, fiktív példákkal szerepelnek. A módosítások célja, hogy az alkalmazás általánosan bemutatható legyen, miközben az eredeti munkafolyamat szervezetspecifikus vagy személyhez köthető részletei nem jelennek meg.

A program megőrzi az elemzett munkafolyamat lényegét: a feladatok rögzítését, ügyintézőkhöz rendelését, határidejük követését, lezárását és az ügyintézői terhelés áttekintését. A `data/demo_data.xlsx` fájl kizárólag demonstrációs adatokat tartalmaz.

## Fő funkciók

- **Új feladat rögzítése:** személy- és ingatlanadatok felvétele, az ügyintéző és az átadás dátumának megadása.
- **Ingatlanadatok kezelése:** az ingatlanok számához igazodó adatbeviteli mezők, ingatlantípus és helyrajzi szám rögzítése.
- **Határidő számítása:** a határidő az átadás dátumától számított nyolc nap.
- **Ügyintézői terhelés megjelenítése:** az ügyintéző kiválasztásakor láthatóvá válik a hozzá tartozó nyitott feladatok száma. A program nem osztja ki automatikusan a feladatokat.
- **Feladatok lekérdezése és követése:** ügyintéző szerinti lista, a közelgő, az aktuális és a lejárt határidők jelzése, valamint a feladatok státuszának megjelenítése.
- **Feladat lezárása:** a teljesített feladat lezárása és a tényleges lezárási dátum, illetve időpont mentése.
- **Helyrajzi szám szerinti keresés:** keresés a rögzített ingatlanok között.
- **Ügyintézői összesítés:** kimutatás ügyintéző és dátumtartomány alapján, a feladatok és ingatlanok számával, valamint a nyitott és lezárt feladatokkal.
- **Adatvédelem és adatbiztonság támogatása:** az Excel-munkafüzet módosítása előtt a program biztonsági másolatot készít.

## Alkalmazásképernyők | Application Screenshots

Az alábbi képernyőképek az alkalmazás főbb funkcióit mutatják be.

The following screenshots illustrate the main features of the application.

### 1. Kezdőképernyő és adatbevitel | Main screen and data entry

![Kezdőképernyő és adatbevitel – Main screen and data entry](docs/screenshots/01_Main_screen_and_data_entry-Kezdőképenyő_adatbevitel.JPG)

### 2. Feladatlista és lezárás | Task list and task completion

![Feladatlista és lezárás – Task list and task completion](docs/screenshots/02_Task_list_and_task_completion-Feladatlista_és_lezárás.JPG)

### 3. Feladatok lekérdezése – 1. nézet | Task search – View 1

![Feladatok lekérdezése – 1. nézet – Task search – View 1](docs/screenshots/03_Task%20search_V01-Feladat_lekérdezés_01.JPG)

### 4. Feladatok lekérdezése – 2. nézet | Task search – View 2

![Feladatok lekérdezése – 2. nézet – Task search – View 2](docs/screenshots/03_Task_search_V02-Feladat_lekérdezés_02.JPG)

### 5. Ügyintézői összesítés | Case officer summary

![Ügyintézői összesítés – Case officer summary](docs/screenshots/04_Case_officer_summary-Ügyintézői_összesítés.JPG)

## Technológiai háttér

- Python
- Tkinter – grafikus felhasználói felület
- pandas – táblázatos adatok kezelése
- openpyxl – Excel-munkafüzetek olvasása és írása
- Jupyter Notebook – a programkód és a magyarázó dokumentáció megjelenítése

## Továbbfejlesztési lehetőségek – 2.0

A jelenlegi, Excel-alapú asztali alkalmazás egy lehetséges továbbfejlesztési iránya a teljes munkafolyamat adatbázis-alapú és webes környezetbe történő áthelyezése.

A tervezett 2.0-s változat főbb elemei:

- **Adatbázis:** az Excel-fájl helyett központi adatbázis – például PostgreSQL – tárolná a feladatokkal, ügyekkel, ügyintézőkkel, ingatlanokkal és határidőkkel kapcsolatos adatokat.
- **Webes kezelőfelület:** az alkalmazás böngészőből lenne elérhető, így nem lenne szükség a program külön telepítésére az egyes munkaállomásokon.
- **Többfelhasználós működés:** a munkatársak saját jogosultságuknak megfelelően férhetnének hozzá a feladatokhoz és az azokhoz kapcsolódó adatokhoz.
- **Központi adatkezelés:** a feladatok állapota, a határidők, a lezárások és a munkaterhelési adatok egyetlen központi rendszerben lennének követhetők.

A továbbfejlesztés célja egy olyan többfelhasználós irodai munkafolyamat-kezelő rendszer kialakítása, amely a jelenlegi alkalmazás funkcionális alapjaira épít, de már központi adatkezelést és hálózati elérést biztosít.

**A 2.0-s változat fejlesztési koncepció, nem része a jelenleg bemutatott 1.0-s alkalmazásnak.**

## Adatelemzési lehetőségek

Az alkalmazásban keletkező strukturált adatok nemcsak a napi munkavégzés támogatására, hanem későbbi adatelemzési feladatokra is felhasználhatók. A továbbfejlesztés egyik lehetséges iránya ezért egy olyan elemzési réteg kialakítása, amely a munkafolyamatok és az ügyek adatainak vizsgálatával támogatja a vezetői döntéseket és a működés értékelését.

Az elemzési lehetőségek két fő területre bonthatók.

### 1. Munkatársi aktivitás és munkavégzés elemzése

A feladatok rögzítési, átadási és lezárási adatainak vizsgálatával elemezhetővé válhat a munkatársak aktivitása és a szervezeti munkaterhelés alakulása.

Lehetséges elemzési szempontok:

- az elvégzett és lezárt feladatok száma, időbeli alakulása;
- a munkatársakhoz rendelt és a még nyitott feladatok mennyisége;
- a feladatok átfutási ideje;
- a határidőre és késve teljesített feladatok aránya;
- a munkaterhelés időbeli változása és munkatársak közötti megoszlása.

Az elemzések célja a munkafolyamatok hatékonyságának, a terhelés eloszlásának és a szervezési folyamatoknak az áttekintése.

### 2. Ügy- és ingatlanadatok elemzése

Az ügyekhez és az ingatlanokhoz kapcsolódó adatok vizsgálata lehetőséget adhat az ügyállomány összetételének és változásainak feltárására.

Lehetséges elemzési szempontok:

- az ügytípusok megoszlása és időbeli változása;
- az ügyek számának alakulása különböző időszakokban;
- az ingatlantípusok és az ingatlanok számának megoszlása;
- az egyes ügytípusokhoz kapcsolódó ingatlanadatok összehasonlítása;
- az ügyállomány összetételének és változásainak vizsgálata.

Az elemzések eredményei táblázatok, statisztikai összesítések és interaktív vizualizációk formájában jeleníthetők meg.

### Az adatelemzési fejlesztési irány célja

A két elemzési terület együttesen lehetőséget teremthet arra, hogy az alkalmazás ne csak az egyedi ügyek és feladatok kezelését, hanem a teljes munkafolyamat adatvezérelt áttekintését is támogassa.

Az adatbázis-alapú 2.0-s változat megfelelő alapot biztosíthatna az adatok rendszeres feldolgozásához, a kimutatások automatizálásához és később egy interaktív vezetői elemzőfelület kialakításához.

Az elemzések során a munkatársi aktivitás mutatóit az ügyek eltérő összetettségével és a munkaterheléssel együtt szükséges értelmezni; az egyes mutatók önmagukban nem tekinthetők a munkavégzés minőségi értékelésének.

**Az adatelemzési funkciók fejlesztési lehetőségek; nem részei a jelenleg bemutatott 1.0-s alkalmazásnak.**

## Mappaszerkezet

```text
Office_Workflow_Management/
│
├── README.md
├── office_workflow_management.ipynb
├── requirements.txt
├── .gitignore
├── LICENSE
│
├── data/
│   └── demo_data.xlsx
│
└── docs/
    ├── screenshots/
    │   ├── 01_Main_screen_and_data_entry-Kezdőképenyő_adatbevitel.JPG
    │   ├── 02_Task_list_and_task_completion-Feladatlista_és_lezárás.JPG
    │   ├── 03_Task%20search_V01-Feladat_lekérdezés_01.JPG
    │   ├── 03_Task_search_V02-Feladat_lekérdezés_02.JPG
    │   └── 04_Case_officer_summary-Ügyintézői_összesítés.JPG
    │
    └── images/
```

## Telepítés és futtatás

### 1. Szükséges környezet

A program futtatásához Python 3 szükséges, továbbá a Python-telepítésnek tartalmaznia kell a Tkinter modult. Windows alatt ezt a hivatalos Python-telepítő általában biztosítja.

### 2. A projekt letöltése

Klónozd a repozitóriumot, vagy töltsd le ZIP-fájlként, majd nyiss terminált a projekt gyökérkönyvtárában.

### 3. Függőségek telepítése

```bash
pip install -r requirements.txt
```

### 4. A notebook indítása

```bash
jupyter lab
```

Nyisd meg az `office_workflow_management.ipynb` fájlt, majd futtasd a kódcellákat a notebookban leírt sorrendben. A Jupyter indítása a projekt gyökérkönyvtárából történjen, hogy a program a `data/demo_data.xlsx` adatfájlt a várt relatív útvonalon találja meg.

## Demonstrációs adatállomány

A `data/demo_data.xlsx` munkafüzet a program kipróbálására szolgáló, fiktív adatokat tartalmaz. A program használata során a munkafüzet tartalma módosulhat, ezért tesztelés előtt célszerű másolatot készíteni róla.

## Fontos működési megjegyzések

- A határidő az átadás dátumától számított nyolc nap alapján képződik.
- Az ügyintézői nyitottfeladat-szám a feladatok elosztásának mérlegelését támogatja, de automatikus feladatkiosztás nincs.
- A késedelmes teljesítés megállapítása a tényleges lezárási dátum és a határidő összehasonlításával történik.
- A régebbi, lezárt feladatoknál, amelyekhez nem áll rendelkezésre tényleges lezárási időpont, ez az adat üres marad; a program nem következteti ki a rögzítés dátumából.
- Az összesítő dátumtartomány-szűrése a feladat rögzítési dátumát használja.

## Licenc

A projekt licencfeltételeit a repozitórium gyökerében található `LICENSE` fájl tartalmazza.
