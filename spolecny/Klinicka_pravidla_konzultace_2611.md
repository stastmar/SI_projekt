# Klinická pravidla – konzultace s lékařem 26. 11. 2026

Tento přehled převádí odpovědi a náměty ze zápisu [Konzultace_lekar_2611.docx](Konzultace_lekar_2611.docx) do společných pravidel návrhu. Při rozporu s dřívějšími týmovými pracovními předpoklady má přednost klinický zápis. Jde o návrhové požadavky, nikoliv o popis již implementovaného systému.

## Upozornění a vyhodnocení tlaku

- **Běžný lékařský alert:** podle dopadové tabulky v zápisu vzniká pouze z týdenního průměru (FP-S04). Průměr se počítá z ranních a večerních měření za několik po sobě jdoucích dnů. Lékař uvedl, že pro komunikaci s ním postačí také průměr za 3 dny; třídenní průměr proto může sloužit jako komunikační výstup, nenahrazuje však pravidlo týdenního alertu.
- **Kritická jednotlivá hodnota:** při tlaku ≥ 180/110 mmHg aplikace ihned vyzve pacienta, aby volal záchrannou službu 155, a to i bez příznaků. Alert lékaři nevzniká; lékař hodnotu uvidí v týdenním výstupu (potvrzeno týmem 16. 12.).
- **Eskalace:** urgentní alert lékaři ani jeho eskalace na zástupce lékaře se nepoužívají. Lékař dostává pouze alerty z týdenního průměru, po 14 dnech bez měření a při opakovaném nepravidelném rytmu.
- **Chybějící měření:** klinický alert lékaři po 14 dnech bez měření (FP-S09).
- **Nepravidelný rytmus:** při opakovaném nepravidelném rytmu se upozorní lékař (FP-S10).
- **Výchozí limity:** dolní tlaková hranice ≤ 110/70 mmHg; dolní tepová hranice ≤ 55/min a horní tepová hranice ≥ 100/min. Limity se vztahují k nastavení lékaře.

## Režim a postup měření

- Lékař nastavuje režim individuálně podle pacienta.
- Běžně se měří alespoň jednou týdně. Nejméně 7 dní před prohlídkou se plánuje měření ráno a večer.
- Měření se provádí ráno a večer, vždy před užitím léků.
- V jedné seanci se provedou dvě měření po sobě s odstupem 1–2 minut.
- Před měřením pacient 5 minut klidně sedí s opřenými zády; půl hodiny před měřením nevykonává fyzickou námahu.
- Aplikace má nabídnout návod krok za krokem a pětiminutovou časomíru.

## Poznámky a výstupy pro lékaře

- Ke každému měření lze připojit poznámku: jak se pacient cítí, stres, užité léky, okolnosti a čas měření.
- Týdenní výstup obsahuje po jednotlivých dnech měření s časy a poznámkami, přehled energetických nápojů a soli za daný den a orientační statistiku.
- Historické výstupy umožňují porovnávat jednotlivé týdny.
- Přehled pacienta zahrnuje hmotnost, kterou upravuje lékař podle posledního vážení.
- Léky na hypertenzi zapisuje lékař; ostatní léky zapisuje pacient. Léky se shrnují ve výstupu pro lékaře.

## Pravidla, která je nutné držet odděleně

- Tři připomínky po zmeškaném individuálně naplánovaném měření jsou pozdější týmové provozní rozhodnutí, nikoliv klinický alert stanovený lékařem. Přesné časové rozestupy nejsou určeny.
- Týmové minimum dvou měřicích dnů týdně není v klinickém zápisu. Lékař uvádí běžně alespoň jedno měření týdně a individuální režim; před kontrolou 7 dní ráno a večer.
- Třídenní průměr pro komunikaci s lékařem se nesmí zaměnit za pravidlo běžného alertu z týdenního průměru.
- Klinický alert po 14 dnech bez měření se nesmí zaměnit za připomínky po zmeškaném plánovaném termínu.
- Odpověď lékaře k barevnému hodnocení pacienta je v zápisu formulována „asi ne“, zatímco dopadová tabulka uvádí ponechání barev podle limitů lékaře. Jde o nejednoznačnost samotného zápisu; další změny barevného hodnocení vyžadují týmové potvrzení.

## Rozhraní a odpovědnosti

- Mobilní aplikace zobrazuje pacientovi pokyny, sbírá a synchronizuje měření a poznámky a poskytuje lokální průvodce. Interní alerty zpracovává server a zobrazuje lékaři v portálu.
- Mobilní aplikace komunikuje s WEB API; nepřistupuje přímo do databáze ani do NIS.
- Integraci NIS zajišťuje role integrátora. Klinická pravidla a datové kontrakty musí být sladěny mezi mobilní aplikací, API/DB a portálem.
- Zápis z konzultace neprokazuje, že popsané funkce již byly implementovány nebo otestovány.

## Trasování požadavků uvedené v zápisu

Zápis výslovně uvádí dopady na tyto položky společného katalogu:
- Upravené požadavky: FP-A12 (průvodce měřením s časomírou, Must), FP-A13, FP-A14, FP-P05, FP-S04, FP-S08 a BP-13.
- Nové požadavky: FP-A17–A20 (poznámky, kalendář, pokyn lékaře, léky), FP-P14–P17 (režim měření, týdenní výstup, srovnání týdnů, přehled pacienta), FP-S09–S11 (14 dní bez měření, nepravidelný rytmus, ukládání a týdenní výstup).
- FP-P12 – eskalace urgentního alertu na zástupce lékaře – je zrušen a přesunut do mimo rozsah.
