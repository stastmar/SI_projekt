# Architektura a datové toky – role 1

Mobilní klient bude obsahovat GUI, validaci, adaptér BLE, adaptér pohybových senzorů, zabezpečené lokální úložiště, autentizaci a synchronizační službu. Komunikuje pouze s WEB API přes HTTPS/JSON; nikdy přímo s DB ani NIS. Integrátor čte DB a předává do NIS tlak a puls. Viz [API v2](../Ema/WEB_API_Ema_v2.md), [ER v2](../Ema/ER_databaze_Ema_v2.md) a [společný DFD](../spolecny/DFD_tok_dat.drawio).

## Zařízení
Aktuálně podporovaný Android/iOS, BLE pro kompatibilní tlakoměr, zabezpečené úložiště a internet pro synchronizaci. Pohybová aktivita využije dostupné systémové rozhraní kroků a aktivních minut; konkrétní platformní API a model tlakoměru se ověří před implementací. Při chybě BLE je možný ruční vstup. Chybějící oprávnění či senzor neznamenají nulovou aktivitu.

## Data
| Lokální entita | Obsah |
|---|---|
| Měření | measurementId (UUID), measuredAt (čas s pásmem), systolic, diastolic, pulse, source, deviceId, irregularRhythm, lokální syncStatus |
| Aktivita | klientské UUID, datum, kroky, aktivní minuty, zdroj telefon, syncStatus |
| Životospráva | klientské UUID, typ (káva / energetický nápoj / slané jídlo), množství, jednotka, čas, poznámka, syncStatus |
| Zařízení | identifikátor z párování, název, stav spojení |
| Doporučení | ID, text lékaře, čas vytvoření, stav přečtení a čekající potvrzení |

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
- **Léky a hmotnost:** současná lokální entita ani API je nepřenáší. Případné rozšíření vyžaduje návrh dat, oprávnění a endpointů napříč rolemi.
- **Autentizace:** komponentový diagram uvádí OIDC/TOTP, zatímco API/DB vlastní login, heslo a MFA. Tým musí zvolit jednu variantu; mobilní klient nemůže současně implementovat obě jako závazný kontrakt.

Žádná z těchto změn se nepovažuje za implementovanou, dokud ji nepotvrdí odpovědné role a společná dokumentace.

## Aktualizace datového návrhu podle týmového dotazníku

Datový model mobilní části musí nově počítat s:
- individuálním plánem měření (četnost, vybrané dny, čas/termín, tolerance upozornění) a datem kontroly; týden před kontrolou se automaticky založí plán měření;
- dvojicí měření v rámci jedné plánované seance, včetně identifikace seance a pořadí; obě hodnoty se uchovají;
- poznámkou pacienta připojenou k měření;
- dolní a horní mezí tepové frekvence;
- evidencí léků určenou lékaři a historií hmotnosti upravovanou pacientem;
- vlastním účtem aplikace a pozdějším propojením účtu s identitou pacienta v NIS.

Alertová logika vychází z týdenního přehledu, ale jednotlivé vysoké měření i opakovaně vysoké měření a výrazný rozdíl v rámci dne mají vyvolat pacientské upozornění s doporučením kontaktovat lékaře. Lékař má mít možnost týdenní přehled exportovat. Přesné klinické prahy, výpočet týdenního souhrnu a tolerance po plánovaném termínu musí dodat/potvrdit lékař a společný tým. Scheduler má kontrolovat nesplněné naplánované termíny.

Jde o požadavky na doplnění společného ER/API, nikoli o tvrzení, že současné endpointy tyto údaje již podporují. Mobilní aplikace nesmí obcházet WEB API ani přistupovat přímo do DB/NIS.
\n\n### Minimální četnost a připomínky\nPlán měření musí podporovat nejméně dva měřicí dny týdně jako základní režim, s možností individuální změny lékařem. Každá plánovaná seance obsahuje dvě po sobě jdoucí hodnoty. Scheduler vyhodnotí nesplněný termín a zajistí tři upozornění; přesné rozestupy upozornění jsou konfigurační parametr.\n