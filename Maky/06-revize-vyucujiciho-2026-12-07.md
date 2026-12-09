# Dopady revize vyučujícího 7. 12. 2026 – role 1

Tento záznam převádí připomínky z PR #4 do úkolů mobilní části. Neznamená, že jsou klinická nebo týmová rozhodnutí již schválena.

## Změny a úkoly pro mobilní část

| Nález revize | Dopad na roli 1 | Stav / vlastník |
|---|---|---|
| Z1 – dva modely alertů | Mobilní klient musí respektovat jediná pravidla API. Z portálové revize vyplývá týdenní průměr a žádný lékařský alert pouze z jedné hodnoty ≥180/110; pacientský pokyn musí být přesně schválený. | Blokuje: společné rozhodnutí + Ema/Sabi |
| Z2 – chybí limity tepu v DB | V mobilní aplikaci nezobrazovat alarmové barvy/hlášení podle tepu, dokud nejsou limity součástí ER/API. | Ema + Sabi; následně Maky |
| Z3 – hmotnost a léky bez DB/API/UC | Nepřidávat do mobilního rozsahu, dokud tým nerozhodne, zda funkci doplní napříč systémem, nebo ji z portálu odstraní. | Společné rozhodnutí; Ema/Maky/Sabi |
| Z4 – režim měření a datum kontroly bez úložiště/API | Mobil potřebuje načíst režim a datum kontroly pro připomínky. Nutné doplnit datový model a endpoint. | Ema + Sabi + Maky |
| Z5 – eskalace alertů v rozporu | Mobilní GUI nesmí slibovat eskalaci. Zda existuje eskalace, musí být shodné v DB/API, stavovém diagramu a portálu. | Společné rozhodnutí; Ema/Sabi |
| Z6 – OIDC vs. vlastní login | Mobilní autentizace se naváže na jedinou zvolenou architekturu; nyní jsou v diagramu a API/DB dvě různé varianty. | Ema + integrátor + tým |
| S1 – poznámka pacienta k měření | Rozhodnout, zda poznámku přidat do JSON, DB a obrazovek měření/historie. | Ema + Maky |
| S2 – dvě měření v seanci | Rozhodnout o identifikaci seance, pořadí měření a pravidlu vyřazení prvního měření z průměru. | Lékař + Ema + Maky |
| S3 – 3 vs. 14 dní bez měření | Použít jednotnou konfigurovatelnou hodnotu; revize ukazuje 14 dní v portálu, starší týmové rozhodnutí uvádí 3 dny. | Sabi + Ema + tým |
| S5 – chybí plánovač | Pokud alerty vznikají z týdenních průměrů / neaktivity, musí server určit časový výpočet. Mobil pouze zobrazí výsledek. | Ema + integrátor |
| S6 – pacient založen v NIS | Bez přímého dopadu na mobilní klient. | Integrátor + Ema |

## Bezpečné zásady pro návrh mobilní aplikace

1. Mobilní aplikace nepřepočítává klinické alerty samostatně a neobsahuje natvrdo neodsouhlasené limity.
2. Offline pokyn lze zobrazit jen s ověřitelnou verzí a stářím lokálně uložené konfigurace; při chybějících či zastaralých datech se neprezentuje jako aktuální pokyn lékaře.
3. Režim měření a připomínky se odvozují z dat dodaných API, ne z lokálně vymyšlených výchozích hodnot.
4. Poznámky a dvojice měření vyžadují společný datový kontrakt a testy idempotence/offline synchronizace.
5. Léky, hmotnost a nové klinické funkce se nezařazují jednostranně do role 1.

## Co musí tým potvrdit před uzavřením

- Jediný model alertů: týdenní průměr vs. jednotlivá měření, urgentní postup, eskalace a rytmus.
- Výchozí doba bez měření: 3 nebo 14 dní.
- Limity tepu a jejich místo v ER/API.
- Režim měření, datum kontroly a reprezentace dvou měření.
- Poznámka pacienta k měření.
- Rozsah evidence léků a hmotnosti.
- Architektura autentizace: OIDC, nebo vlastní autentizace.

**Poznámka:** jde o technické dopady revize vyučujícího, nikoli o klinické doporučení. Hodnoty a postupy pro pacienta musí potvrdit ošetřující lékař a tým.

## Stav po vyplnění týmového dotazníku

Týmový dotazník uzavřel část dříve otevřených funkčních rozhodnutí:
- Alerty: týdenní přehled, pacientské upozornění při vysokém výsledku, při opakování vysokého výsledku a výrazném rozdílu během dne; export přehledu pro lékaře.
- Neaktivita: podle individuálního naplánovaného termínu a tolerance v řádu hodin, nikoli pevně 3/14 dní.
- Tep: ukládat dolní a horní limit.
- Režim: lékař určuje četnost/režim, pacient volí konkrétní dny; týden před kontrolou se automaticky naplánuje měření.
- Seance: vždy dvě měření, obě se ukládají; neúplná dvojice se doplní.
- Poznámka k měření: ano, ukládá se a je dostupná lékaři.
- Léky a hmotnost: ano; léky pro lékaře, hmotnost může upravovat pacient.
- Autentizace: vlastní registrace/přihlášení, bez OIDC.
- NIS: pacient může začít lokálním účtem a později jej lékař propojí se záznamem v NIS; technický postup propojení není rozhodnut.

Automatická kontrola zmeškaných termínů poběží pomocí scheduleru.

### Zbývající otevřené závislosti

1. Lékař/tým musí určit klinické prahy pro vysoký tlak a tep, význam „výrazného rozdílu“ a přesný text pacientského upozornění.
2. Je třeba definovat výpočet týdenního přehledu a zda/za jakých podmínek se některá z dvojice hodnot vyřazuje. Dotazník určil, že obě hodnoty se ukládají, nikoli algoritmus průměrování.
3. Je třeba určit přesnou toleranci po plánovaném měření (dotazník uvádí řád hodin).
4. Ema/API/DB musí doplnit režim, termíny, seance, pořadí měření, poznámku, tepové limity, léky, hmotnost a podporu exportu.
5. Je třeba specifikovat bezpečné propojení lokálního účtu s identitou v NIS a odpovědnost integrátora.
6. Před finálním GUI potvrdit přesné pokyny k měření (klid před měřením a čas vůči lékům/aktivitě) s lékařem.

Účastníci rozhodování nebyli v podkladu uvedeni a nejsou zde doplňováni.
\n\n### Doplnění po upřesnění četnosti a připomínek\n- Základní režim: nejméně dva měřicí dny týdně; lékař může četnost individuálně upravit.\n- Každá měřicí seance obsahuje dvě měření za sebou a obě hodnoty se ukládají.\n- Při nesplnění naplánovaného termínu systém odešle tři upozornění. Přesné časové rozestupy jsou konfigurační parametr.\n