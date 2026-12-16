# Dopady revize vyučujícího 7. 12. 2026 – role 1

Tento dokument eviduje dopady revize na pacientskou mobilní aplikaci. Klinická pravidla jsou následně ověřena zápisem konzultace s lékařem z 26. 11. 2026; jejich konsolidované znění je v [klinickém přehledu](../spolecny/Klinicka_pravidla_konzultace_2611.md).

## Uzavřené klinické rozpory

| Oblast | Platné pravidlo | Dopad na roli 1 |
|---|---|---|
| Běžný alert tlaku | Alert vychází z týdenního průměru ranních a večerních měření. Třídenní průměr je přijatelný pro komunikaci s lékařem, nikoliv jako náhrada týdenního alertu. | Mobil zobrazuje souhrn a data podle API; klinický výpočet neprovádí lokálně. |
| Kritická hodnota | Jednotlivý tlak ≥ 180/110 mmHg: pacient má ihned volat 155 i bez příznaků. Server urgentní alert lékaři nevytváří; lékař hodnotu uvidí v týdenním výstupu (týmové rozhodnutí 16. 12.). | Mobil musí zobrazit schválený urgentní pokyn; interní alert není pacientskou notifikací. |
| Eskalace | Eskalace na zástupce lékaře se ruší. | GUI ani mobilní dokumentace nesmí slibovat předání zástupci. |
| Neaktivita | Klinický alert lékaři po 14 dnech bez měření. | Mobil zobrazuje stav plánu; alert vyhodnocuje server. |
| Tep | Dolní limit ≤ 55/min a horní limit ≥ 100/min. | Limity musí být dostupné z API; do té doby se nevymýšlí lokální hranice. |
| Režim | Lékař nastavuje individuální režim; běžně alespoň jednou týdně, 7 dní před kontrolou ráno a večer. | Kalendář a připomínky vycházejí z režimu a data kontroly z API. |
| Postup | Ráno a večer před léky, dvě měření s odstupem 1–2 minut, 5 minut klidu vsedě a 30 minut bez fyzické námahy. | Průvodce měřením a pětiminutová časomíra. |

## Týmová provozní rozhodnutí – oddělená od klinických pravidel

- Tři připomínky po zmeškaném individuálně naplánovaném měření jsou týmové rozhodnutí. Jejich přesné rozestupy nejsou určeny.
- Minimálně dva měřicí dny týdně nejsou v lékařském zápisu; klinický podklad uvádí běžně alespoň jednou týdně a individuální režim. Proto je v klinické dokumentaci nepoužíváme jako lékařem stanovené minimum.
- Vlastní registrace/přihlášení je týmová volba; OIDC není požadováno.
- Propojení s NIS a vlastní NIS integrace jsou odpovědností integrátora, nikoliv role 1.

## Otevřené technické závislosti

| Závislost | Potřebné doplnění | Odpovědnost |
|---|---|---|
| Dvojice měření | Návrhové ER/API rozšíření o sessionId, pořadí, čas a poznámku je zapracováno; zbývá implementace a test. | Role 3 (API/DB), návazně role 1 |
| Režim a kontrola | Návrhová tabulka RezimMereni a endpoint pro mobilní čtení jsou doplněny; zbývá implementace a test. | Role 3, portál |
| Tepové limity | Pole dolní/horní tepové hranice jsou doplněna v návrhu ER/API; zbývá implementace a test správy lékařem. | Role 3, portál |
| Léky a hmotnost | Návrhové entity a endpointy jsou doplněny; zbývá implementace a ověření oprávnění. | Role 3, portál |
| Týdenní výstup | Jednotný výpočet týdenního průměru, denní řádky, časy, poznámky, energetické nápoje, sůl, orientační statistika a historie týdnů. | Role 3, portál |
| Připomínky | API musí vracet individuální plán; tři týmové připomínky oddělit od 14denního klinického alertu. | Role 3, role 1 |
| Offline pokyn | Verze a stáří klinické konfigurace; při chybějících/zastaralých datech neprezentovat neověřený limit jako platný. | Role 3, role 1 |

## Stav výstupu role 1

Tato větev obsahuje návrhovou dokumentaci mobilní aplikace, GUI, diagramy a návrh testů. Neobsahuje hotovou mobilní implementaci ani provedené funkční/integrační testy. Mobilní aplikace nepřistupuje přímo do DB/NIS a nepřebírá odpovědnost integrátora.

Návrhové soubory role 3 (ER/API) a portálový stavový diagram byly v této větvi sladěny s klinickým přehledem. Starší binární Word popis alertu a rastrový náhled portálu nebyly touto textovou úpravou regenerovány; pro další prezentaci se mají obnovit podle nového klinického přehledu a dokumentu Sabi/Klinicke_dopady_konzultace_2611.md. Implementace endpointů ani běh testů nejsou tímto potvrzeny.