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

## Stav po ověření klinických pravidel lékařem

Klinicky závazným podkladem pro roli 1 je zápis [Konzultace_lekar_2611.docx](../spolecny/Konzultace_lekar_2611.docx), konzultace 26. 11. 2026. Tímto zápisem se nahrazují rozporné pracovní předpoklady uvedené výše:

- Alert lékaři se vyhodnocuje z průměru několika po sobě jdoucích dnů (ráno a večer); pro komunikaci stačí průměr za 3 dny, běžným výstupem je týdenní průměr.
- Při tlaku ≥ 180/110 aplikace vyzve pacienta, aby ihned volal 155, a vzniká urgentní alert lékaři. Eskalace na zástupce lékaře je zrušena.
- Alert lékaři při chybějícím měření nastává po 14 dnech bez měření.
- Výchozí dolní limity: tlak ≤ 110/70 a tep ≤ 55; horní limit tepu ≥ 100.
- Lékař stanoví individuální režim. Jinak se měří alespoň jednou týdně; nejméně 7 dní před kontrolou se plánuje měření ráno a večer.
- Měření probíhá ráno a večer před léky, vždy dvakrát po sobě s odstupem 1–2 minut. Předtím 5 minut klidu vsedě s opřenými zády; půl hodiny před měřením bez fyzické námahy.
- Průvodce má obsahovat postup měření a časomíru. Poznámka k měření zahrnuje pocity, stres, užité léky a okolnosti.
- Týdenní výstup obsahuje denní hodnoty s časy a poznámkami, energetické nápoje, sůl a orientační statistiku; historické výstupy umožní porovnání týdnů.
- Léky na hypertenzi zapisuje lékař, ostatní léky pacient. Hmotnost upravuje lékař podle posledního vážení.

### Rozlišení klinického podkladu a týmového řešení

Tři upozornění po zmeškaném termínu a minimálně dva měřicí dny týdně pocházejí z pozdějšího týmového upřesnění, nikoli z lékařského zápisu. Nejsou proto uváděna jako klinicky ověřené pravidlo. Klinicky potvrzený alert lékaři po 14 dnech bez měření zůstává zachován.

Vlastní registrace a přihlášení a pozdější propojení účtu s NIS jsou technická rozhodnutí. Mobilní aplikace komunikuje přes WEB API; přímý přístup do DB/NIS ani implementace integrace NIS nejsou součástí role 1.

Účastníci týmového rozhodování nejsou v dostupném podkladu uvedeni a nejsou doplňováni.

