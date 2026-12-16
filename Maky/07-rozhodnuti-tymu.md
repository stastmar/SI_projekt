# Týmová rozhodnutí – HypertenzeApp

Tento dokument zachycuje týmová provozní a technická rozhodnutí. Klinická pravidla z konzultace s lékařem mají přednost a jsou shrnuta v [klinickém přehledu](../spolecny/Klinicka_pravidla_konzultace_2611.md).

## Výsledek týmového dotazníku

| Oblast | Týmové rozhodnutí / stav |
|---|---|
| Upozornění na tlak | Týdenní přehled; pacientské upozornění při vysokém výsledku, opakování vysokého výsledku při dalším měření a výrazném rozdílu mezi měřeními v jednom dni. Týdenní přehled lze exportovat pro lékaře. Klinický alert se však řídí lékařským zápisem: běžný alert pouze z týdenního průměru; při jednotlivém tlaku ≥ 180/110 jen pokyn pacientovi volat 155, bez alertu lékaři. |
| Chybějící měření | Klinický alert lékaři po 14 dnech bez měření. Odděleně týmově: tři připomínky po zmeškaném individuálně naplánovaném termínu; přesné časové rozestupy nejsou určeny. |
| Tepová frekvence | Ukládají se dolní a horní limity podle lékařského zápisu: dolní ≤ 55/min, horní ≥ 100/min. |
| Režim měření | Lékař určuje režim a četnost individuálně; běžně alespoň jednou týdně. Nejméně 7 dní před kontrolou se plánuje měření ráno a večer. Pacient si v rámci lékařem nastaveného režimu může volit konkrétní dny v kalendáři. |
| Dvě měření | Při každé seanci se provedou dvě měření za sebou s odstupem 1–2 minut. Obě hodnoty se uloží. |
| Poznámka | Pacient může přidat poznámku ke každému měření; zahrnuje pocity, stres, užité léky a okolnosti/čas měření. |
| Léky | Léky na hypertenzi zapisuje lékař, ostatní léky pacient. |
| Hmotnost | Hmotnost podle posledního vážení upravuje lékař; pacient ji v mobilní aplikaci neupravuje. |
| Přihlášení | Vlastní registrace a přihlášení; OIDC není požadováno. MFA a bezpečnostní podmínky musí odpovídat společné bezpečnostní specifikaci. |
| NIS | Pacient může nejprve používat lokální účet v aplikaci; lékař jej následně propojí se záznamem pacienta v NIS. Technický způsob propojení a vlastní integraci řeší integrátor. |
| Automatické kontroly | Kontrola chybějících měření poběží automaticky pomocí plánované úlohy na serveru. |

## Rozlišení klinických a týmových pravidel

1. Lékařský alert při neaktivitě po 14 dnech není totéž co tři pacientské připomínky po zmeškaném naplánovaném měření.
2. Lékařský zápis uvádí běžně alespoň jedno měření týdně a individuální režim. Minimum dvou měřicích dnů týdně není klinicky potvrzeno a není zde stanoveno jako závazné minimum.
3. Běžný lékařský alert se vyhodnocuje z týdenního průměru; třídenní průměr může sloužit pro komunikaci s lékařem. Jednotlivý tlak ≥ 180/110 je samostatná urgentní výjimka.
4. Při urgentní hodnotě pacient volá 155. Urgentní alert lékaři se neodesílá a eskalace na zástupce lékaře se ruší (potvrzeno týmem 16. 12.).

## Otevřené technické návaznosti

- Role 3 musí implementovat a otestovat návrhové ER/API rozšíření pro seanci dvou měření, pořadí a poznámku.
- Role 3 musí implementovat endpointy pro individuální režim, datum kontroly a tepové limity.
- Role 3 musí implementovat a otestovat datový model/API pro léky, hmotnost a oprávnění k jejich zápisu.
- Portál a API musí poskytovat týdenní výstup a historické porovnání podle klinického zápisu.
- Přesné časové rozestupy tří týmových připomínek nejsou stanoveny; nesmí se zaměnit s 14denním klinickým alertem.

**Poznámka:** jde o dokumentaci týmových rozhodnutí a závislostí, nikoliv o potvrzení, že současné API/DB tyto funkce již podporují.