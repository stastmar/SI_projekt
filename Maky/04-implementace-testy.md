# Návrh implementace a testování

Odevzdává se dokumentace. Budoucí implementace může využít .NET MAUI/C# pro Android a iOS podle [návrhu Emy](../Ema/Implementace_Ema_v2.md); technologie není vydávána za definitivně schválenou.

## Budoucí vrstvy a postup
GUI a navigace, doménové modely, lokální chráněné úložiště, BLE a pohybové adaptéry, autentizace, API klient a synchronizační služba. Nejprve potvrdit kontrakt a oprávnění, následně navrhnout úložiště a rozhraní zařízení, implementovat obrazovky, integraci a automatizované testy. CI je plánována v GitHub Actions; žádné sestavení ani běh aplikace není součástí tohoto výstupu.

## Návrh testovacích scénářů
Níže jsou doplňkové scénáře role 1, nikoli nový závazný katalog. Vazbu na A-01–A-03 a BT-03 je nutné potvrdit podle [společného testování](../Sabi/17_Testovani.docx).

| Scénář | Očekávaný výsledek |
|---|---|
| Ruční měření a BLE | Validní údaje, správný zdroj a identifikátor; při odpojení nabídka ručního vstupu |
| Offline měření | Trvalá fronta, stav čeká, po návratu sítě potvrzení |
| Opakování UUID | 200 bez duplicity; změněný obsah 409 |
| Chybný vstup | Validace a 422 bez nekonečného opakování |
| Životospráva | Všechny tři typy a správné jednotky |
| Aktivita | Denní kroky a minuty; chybějící data nejsou nula |
| Relace a oprávnění | 401 obnova relace; 403 zastavení; žádná data jiného účtu |
| Výpadek API | Fronta zachová záznam, opakování s odstupem |
| Doporučení offline | Cache a potvrzení prvního přečtení po návratu sítě |
| Mazání | Jen prokazatelně neodeslaný lokální záznam |
| Přístupnost | Textový indikátor stavu, čitelnost a ovládání |

Nyní lze kontrolovat konzistenci dokumentace, kontraktů, scénářů a GUI. Funkční, integrační, bezpečnostní a zařízeníové testy jsou plánované, nikoli provedené.

## Vazba na testy Sabi – ověřeno v 17_Testovani.docx
| ID | Kritérium návrhu |
|---|---|
| A-01 | 135/85, puls 72, uložit a zobrazit v historii |
| A-02 | Offline fronta, po připojení odeslat a označit synchronizováno |
| A-03 | Energetický nápoj do 3 klepnutí a zobrazení v historii |
| S-01/S-02 | Stejné UUID a obsah: 200 bez duplicity; jiný obsah: 409 |
| BT-01 | Cizí pacient: 403 bez dat, audit na serveru |
| BT-03 | 150 požadavků/min, od 101. 429; offline 185/115, výzva do 2 s, po připojení alert v portálu. Testovací limit musí být nastaven lékařem tak, aby hodnota byla kritická; nejde o univerzální klinickou hranici. |
| BT-05 | API validace dle BP-06, TLS 1.0 odmítnuto |
Pouze syntetická data (NFP-14). Jde o kontrolu návrhu, nikoli provedené funkční testy. Test BT-03 je třeba sladit se změnovým zněním BP-13 společně se Sabi.


## Doplňkové kontroly podle revize z 7. 12. 2026

| Kontrola | Očekávaný výsledek / podmínka |
|---|---|
| Týdenní průměr | Mobilní a portálová část zobrazují stejné období a hodnoty podle jediného kontraktu API. |
| Jednotlivé kritické měření | Aplikace zobrazí pouze schválený pokyn pro pacienta; vznik/ne-vznik lékařského alertu odpovídá sjednocenému pravidlu. |
| Offline klinické pokyny | Cache je verzovaná a její stáří je ověřeno; při chybějící/zastaralé cache se neprezentuje neověřený limit jako platný. |
| Režim měření | Připomínky odpovídají režimu a datu kontroly načteným z API; bez těchto dat se režim nevydává za pokyn lékaře. |
| Dvě měření v seanci | Zachová se pořadí a vazba dvojice; výpočet průměru respektuje schválené pravidlo vyřazení. |
| Poznámka k měření | Poznámka se bezpečně uloží a zobrazí, pokud bude doplněna do API/ER a společného JSON kontraktu. |
| Autentizace | Mobilní klient používá pouze týmově zvolenou variantu OIDC nebo vlastní autentizace; tokeny a MFA odpovídají stejné specifikaci. |
| Léky a hmotnost | Testovat až po rozhodnutí o rozsahu, datovém modelu, API a oprávněních. |

Jde o návrh testů, nikoli o provedené testování. Otevřené body a jejich vlastníci jsou uvedeni v [dopadu revize vyučujícího](06-revize-vyucujiciho-2026-12-07.md).

## Doplňující scénáře podle týmového dotazníku

| Scénář | Očekávaný výsledek |
|---|---|
| Dvojice měření | Plánovaná seance vyžaduje dvě měření; obě se uloží se společným ID seance a pořadím. Neúplná seance vyzve k doplnění. |
| Poznámka k měření | Poznámka se uloží spolu s měřením a je dostupná v lékařském přehledu. |
| Individuální plán | Připomínky odpovídají četnosti/režimu lékaře a dnům zvoleným pacientem; kontrola založí plán měření týden před termínem. |
| Zmeškaný termín | Scheduler vyhodnotí nesplněný plánovaný termín po uplynutí konfigurované tolerance v řádu hodin. |
| Upozornění na tlak | Pacient dostane schválené upozornění při vysokém výsledku, opakování vysokého výsledku a výrazném rozdílu v rámci dne; týdenní přehled lze exportovat lékaři. |
| Tepové limity | Dolní a horní limit se načtou z API; aplikace je nezakóduje napevno. |
| Léky a hmotnost | Oprávnění odpovídají rolím: léky jsou určeny lékaři, hmotnost může upravovat pacient. |
| Registrace a NIS | Pacient založí účet v aplikaci a později se bezpečně propojí s identitou pacienta v NIS; konkrétní integrační postup je otevřený. |

Testovací scénáře jsou návrhem. Výpočet týdenního průměru, klinické prahy, tolerance upozornění a algoritmus případného vyřazení měření musí být specifikovány před implementačním testováním.
\n\n| Minimální četnost | Základní režim nabízí nejméně dva měřicí dny týdně; lékař může četnost individuálně změnit. |\n| Tři upozornění | Při nesplnění naplánovaného termínu systém zajistí tři upozornění podle konfigurovaného časování. |\n