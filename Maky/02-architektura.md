# Architektura a datové toky – role 1

Mobilní klient bude obsahovat GUI, validaci, adaptér BLE, adaptér pohybových senzorů, zabezpečené lokální úložiště, autentizaci a synchronizační službu. Komunikuje pouze s WEB API přes HTTPS/JSON; nikdy přímo s DB ani NIS. Integrátor čte DB a předává do NIS tlak a puls. Viz [API v2](../Ema/WEB_API_Ema_v2.md), [ER v2](../Ema/ER_databaze_Ema_v2.md) a [společný DFD](../spolecny/DFD_tok_dat.drawio).

## Zařízení
Aktuálně podporovaný Android/iOS, BLE pro kompatibilní tlakoměr, zabezpečené úložiště a internet pro synchronizaci. Pohybová aktivita využije dostupné systémové rozhraní kroků a aktivních minut; konkrétní platformní API a model tlakoměru se ověří před implementací. Při chybě BLE je možný ruční vstup. Chybějící oprávnění či senzor neznamenají nulovou aktivitu.

## Data
| Lokální entita | Obsah |
|---|---|
| Měření | measurementId (UUID), measuredAt (čas s pásmem), systolic, diastolic, pulse, source, deviceId, irregularRhythm, sessionId, pořadí měření v seanci, poznámka pacienta, lokální syncStatus |
| Aktivita | klientské UUID, datum, kroky, aktivní minuty, zdroj telefon, syncStatus |
| Životospráva | klientské UUID, typ (káva / energetický nápoj / slané jídlo), množství, jednotka, čas, poznámka, syncStatus |
| Zařízení | identifikátor z párování, název, stav spojení |
| Doporučení | ID, text lékaře, čas vytvoření, stav přečtení a čekající potvrzení |
| Režim měření | Individuální frekvence, dny, ranní/večerní režim, datum kontroly, platnost a verze |
| Léky | Název, dávkování, typ léku a autor zápisu podle oprávnění |
| Hmotnost | Hodnota, datum měření a lékař, který údaj zapsal |

Názvy JSON polí aktivity a životosprávy a pravidla aktualizace denního souhrnu musí potvrdit role 3; ER v2 obsahuje klientská UUID. U ručního měření bez zařízení je FK v ER nullable; přesnou reprezentaci deviceId a neznámého příznaku rytmu v API je nutné potvrdit.

## Synchronizace
Po validaci se záznam trvale uloží lokálně. POST /api/v1/pacienti/{id}/mereni s tokenem použije stejné UUID a obsah při opakování. 201 nebo 200 potvrzuje uložení; timeout/5xx znamená opakování s odstupem; 401 obnovu relace, 403 zastavení a kontrolu oprávnění, 422 opravu vstupu, 409 konflikt k vyřešení bez automatického přepsání. Při nejistém doručení nelze záznam považovat za bezpečně neodeslaný. Pacient nesmí měnit potvrzené záznamy.

Aktivita a životospráva se odesílají na /pacienti/{id}/aktivity a /zivotosprava. Historie, graf, souhrn, limity a doporučení se načítají přes API v2. Doporučení se uchovají offline; při prvním zobrazení se odešle PATCH /doporuceni/{id}, případně z fronty. Lokální cache se oddělí podle účtu.

## DFD a bezpečnost
F1: tlak, puls, identifikátor a dostupný příznak rytmu z BLE; ruční vstup životosprávy od pacienta. F2: měření, aktivita, životospráva a potvrzení přečtení přes HTTPS s tokenem. F3: potvrzení uložení, historie, limity a doporučení. Upřesnění společného DFD předat týmu.
Bezpečnost, GDPR a audit se řídí [společnou kapitolou](../spolecny/06_Bezpecnost_GDPR.docx); tokeny a zdravotní cache musí být chráněné, logy bez citlivých údajů. Retence NFP-16 zůstává otevřená.

## Upřesnění podle společné tabulky
BP-01: access token nejvýše 15 minut, refresh token Keychain/Keystore. BP-02: zámek po 5 minutách, PIN/biometrie, vzdálené zneplatnění tokenů. BP-04: pouze potvrzený spárovaný tlakoměr. BP-15: neodeslaná měření uchovat nejméně 30 dní. BP-13 a FP-A14 (změnové znění): lokálně vyhodnotit kritickou hranici lékaře a zobrazit jeho schválené pokyny i offline; cache musí obsahovat verzi a stáří limitů a pokynů. Postup při nedostupné cache a klinická pravidla potvrdit s týmem. HTTP 429 respektuje Retry-After, pokud je dostupný, a zachová frontu. TLS nejméně 1.2 (BP-06).


## Dopady revize vyučujícího z 7. 12. 2026

Před implementací je nutné sladit datový kontrakt mobilní aplikace s ER/API v2:

- **Měření:** doplnit rozhodnutí, zda JSON měření obsahuje poznámku pacienta, seanceId, pořadí měření a příznak vyřazení z průměru. Dvojice ranních/večerních měření musí být reprezentovatelná bez ztráty vazby.
- **Režim a kontrola:** aplikace potřebuje načítat verzovaný režim měření a datum další kontroly, aby připomínky odpovídaly pokynu lékaře. V aktuálním ER/API tato data nemají potvrzené úložiště ani endpoint.
- **Alerty a offline režim:** pravidla týdenního průměru, urgentního jednotlivého měření a pokynů pro pacienta musí mít jediný zdroj pravdy v API/klinické konfiguraci. Offline cache musí nést verzi a stáří pravidel; při chybějící či zastaralé cache aplikace nesmí prezentovat neověřený limit jako platný.
- **Léky a hmotnost:** návrhové ER/API byly doplněny o přehled léků a hmotnosti. Léky na hypertenzi zapisuje lékař, ostatní léky pacient; hmotnost zapisuje/upravuje lékař. Mobilní klient respektuje tato oprávnění a nesmí pacientovi nabídnout úpravu hmotnosti ani léků na hypertenzi.
- **Autentizace:** komponentový diagram uvádí OIDC/TOTP, zatímco API/DB vlastní login, heslo a MFA. Tým musí zvolit jednu variantu; mobilní klient nemůže současně implementovat obě jako závazný kontrakt.

Žádná z těchto změn se nepovažuje za implementovanou, dokud ji nepotvrdí odpovědné role a společná dokumentace.

## Datový návrh podle lékařské konzultace

Mobilní datový model a kontrakt API musí umožnit:
- dvě měření v jedné seanci, s odstupem 1–2 minut, se zachováním obou hodnot, pořadí a společné identifikace seance;
- poznámku k měření a čas měření;
- lékařem nastavený individuální režim a datum kontroly;
- týdenní výstup s denními hodnotami, časy, poznámkami, přehledem energetických nápojů a soli a orientační statistikou;
- historické týdenní souhrny pro vzájemné porovnání;
- přehled léků a hmotnosti v souladu s oprávněními: léky na hypertenzi zapisuje lékař, ostatní léky pacient; hmotnost upravuje lékař podle posledního vážení.

Klinické výpočty a upozornění:
- běžný lékařský alert se vyhodnocuje z týdenního průměru ranních a večerních měření; pro komunikaci s lékařem postačí také průměr za 3 dny, který ale nenahrazuje týdenní alert;
- při jednotlivém tlaku ≥ 180/110 se pacientovi zobrazí pokyn ihned volat 155 a vzniká urgentní alert lékaři; ruší se pouze eskalace na zástupce;
- alert lékaři při neaktivitě nastává po 14 dnech bez měření;
- výchozí dolní hranice: tlak ≤ 110/70 a tep ≤ 55; horní hranice tepu ≥ 100.

Postup měření: ráno a večer před léky, dvě měření po sobě s odstupem 1–2 minut, předtím 5 minut klidu vsedě s opřenými zády a bez fyzické námahy půl hodiny před měřením.

Tři připomínky po zmeškaném individuálně naplánovaném měření jsou týmové provozní rozhodnutí; přesné rozestupy nejsou stanoveny. Klinický alert lékaři po 14 dnech bez měření je samostatný. Lékařská konzultace uvádí běžně alespoň jedno měření týdně a individuální režim; minimum dvou dnů týdně v ní stanoveno není. Návrhové ER/API v2 byly v této větvi doplněny o sessionId, pořadí a poznámku měření, individuální režim a datum kontroly, tepové limity, léky a hmotnost. Jde stále o návrhový kontrakt, nikoliv o ověřenou implementaci endpointů; role 3 musí potvrdit migraci ER diagramu a implementační návaznosti. Mobilní aplikace nesmí tyto funkce vydávat za provozně dostupné, dokud role 3 návrhový kontrakt neschválí, neimplementuje a neotestuje. Přesná reprezentace dat a endpointy vyžadují koordinaci s rolí API/DB. Přesná reprezentace dat a endpointy vyžadují koordinaci s rolí API/DB. Mobilní aplikace nikdy nepřistupuje přímo do DB ani NIS; propojení s NIS je odpovědností integrátora.

