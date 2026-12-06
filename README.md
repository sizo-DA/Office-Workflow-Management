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

## Technológiai háttér

- Python
- Tkinter – grafikus felhasználói felület
- pandas – táblázatos adatok kezelése
- openpyxl – Excel-munkafüzetek olvasása és írása
- Jupyter Notebook – a programkód és a magyarázó dokumentáció megjelenítése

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
