# Požadavky a případy užití – role 1

Jde o návrh pacientské mobilní aplikace, nikoli o dodávku funkčního softwaru. Jediným závazným katalogem je [společná tabulka požadavků](../spolecny/Pozadavky_spolecne.xlsx); zde jsou popsány scénáře mobilní části, nikoli další sada požadavků.

## Aktéři a scénáře
Pacient se přihlašuje s MFA, pořizuje měření, prohlíží historii, eviduje životosprávu, sleduje aktivitu, čte doporučení a nastavuje připomínky. BLE tlakoměr se účastní párování, spojení, přenosu měření a zjištění stavu. WEB API zajišťuje autentizaci, synchronizaci, historii, limity a doporučení. Telefonní senzory jsou součástí zařízení pacienta.

- Ruční měření: pacient zadá tlak, puls a čas; aplikace validuje a uloží záznam do lokální fronty. Po dostupnosti sítě jej odešle. Při výpadku zůstane čekající.
- BLE: pacient vybere kompatibilní tlakoměr, potvrdí párování, aplikace přijme měření a identifikátor zařízení; při chybě nabídne opakování nebo ruční vstup.
- Životospráva: pacient zadá kávu, energetický nápoj (počet kusů) nebo slané jídlo (málo/středně/hodně), čas a případnou poznámku.
- Aktivita: aplikace po udělení oprávnění načte denní kroky a aktivní minuty z telefonu; nedostupnost dat nezamění za nulu.
- Historie: pacient vybere období a detail či graf; vidí stav synchronizace a individuální limity. Smazat může pouze neodeslaný lokální záznam; serverové opravy provádí lékař s historií změn.
- Doporučení: pacient čte text lékaře i offline; první zobrazení se potvrdí API po dostupnosti sítě.

Aplikace sama nediagnostikuje ani nevytváří léčebná doporučení. Interní alerty jsou určeny lékaři a pacient je nevidí; při kritickém tlaku ≥ 180/110 však mobilní aplikace zobrazí samostatný urgentní pokyn ihned volat 155, i bez příznaků a bez připojení k internetu. Klinická pravidla jsou shrnuta v [klinickém podkladu](../spolecny/Klinicka_pravidla_konzultace_2611.md).

Viz [diagramy](diagramy/README.md), [architektura](02-architektura.md) a [společná bezpečnostní kapitola](../spolecny/06_Bezpecnost_GDPR.docx).

## Trasování společných požadavků
FP-A01 přihlášení; A02 ruční měření; A03–A04 párování a přenos; A05–A06 offline a stav; A07 rychlý záznam; A08–A09 historie, graf a detail; A10 kroky a aktivní minuty; A11 doporučení a upozornění na nové doporučení; A12 průvodce (klid, manžeta, dvě měření); A13 připomínky ráno a večer; A14 kritické upozornění podle změnového znění; A15 příznak rytmu; A16 volitelné motivační prvky (série dnů bez energetického nápoje, týdenní souhrn). NFP-10: sůl a energetický nápoj nejvýše tři klepnutí. Káva je doplnění podle ER v2, nikoli změna společného katalogu.


## Klinické požadavky ověřené konzultací s lékařem 26. 11. 2026

Klinická pravidla vycházejí ze zápisu [Konzultace_lekar_2611.docx](../spolecny/Konzultace_lekar_2611.docx) a mají přednost před dřívějšími pracovními odhady:

- Běžný lékařský alert se vyhodnocuje z týdenního průměru ranních a večerních měření. Lékař uvedl, že pro komunikaci s ním postačí také průměr za 3 dny; třídenní průměr však nenahrazuje pravidlo alertu z týdenního průměru.
- Při jednotlivém tlaku ≥ 180/110 aplikace vyzve pacienta, aby ihned volal 155, i bez příznaků. Urgentní alert lékaři ani eskalace na zástupce lékaře nevznikají; lékař hodnotu uvidí v týdenním výstupu.
- Upozornění lékaři na chybějící měření nastává po 14 dnech bez měření.
- Výchozí dolní hranice jsou tlak ≤ 110/70 a tep ≤ 55; horní hranice tepu je ≥ 100.
- Režim měření nastavuje lékař individuálně. Jinak se měří alespoň jednou týdně; nejméně 7 dní před kontrolou se plánuje měření ráno a večer.
- Každá měřicí seance obsahuje dvě měření po sobě s odstupem 1–2 minut. Před měřením pacient 5 minut klidně sedí s opřenými zády a půl hodiny před měřením nevykonává fyzickou námahu. Měří ráno a večer před užitím léků.
- Pacient může připojit poznámku k měření (pocity, stres, užité léky a okolnosti/čas měření).
- Lékařský týdenní výstup obsahuje měření po dnech včetně času a poznámek, přehled energetických nápojů a soli a orientační statistiku. Historie umožňuje porovnávat týdny.
- Léky na hypertenzi zapisuje lékař, ostatní léky pacient. Hmotnost v přehledu pacienta upravuje lékař podle posledního vážení.

Tyto klinické údaje nahrazují rozporné dřívější pracovní formulace v tomto dokumentu.

## Rozhraní klinických pravidel a týmového řešení

Klinické požadavky jsou uvedeny výše podle konzultace s lékařem. Týmový dotazník může doplňovat technické a organizační řešení, ale nesmí měnit klinicky ověřené hodnoty:

- Mobilní aplikace zobrazuje lékařem nastavený režim a připomínky. Před kontrolou musí podporovat plán sedmi dní měření ráno a večer; běžná frekvence je podle individuálního pokynu lékaře, nejméně jednou týdně.
- Tři připomínky po zmeškaném individuálně naplánovaném měření jsou týmové provozní rozhodnutí; jejich přesné časové rozestupy nejsou stanoveny. Nejde o klinický alert. Klinický alert lékaři po 14 dnech bez měření zůstává samostatný. Lékařská konzultace uvádí běžně měření alespoň jednou týdně a individuální režim podle lékaře; minimálně dva dny týdně nejsou v klinickém zápisu stanoveny.
- Aplikace uchovává obě hodnoty z dvojice měření a jejich pořadí; klinický výpočet průměru musí respektovat pravidla společného API a odborné specifikace.
- Vlastní registrace/přihlášení a pozdější propojení pacienta s NIS jsou technické rozhodnutí týmu. Mobilní aplikace komunikuje přes WEB API; vlastní integraci NIS zajišťuje integrátor.
- Klinické limity, výpočet průměrů a urgentní text se nesmějí svévolně měnit v mobilním klientovi.

