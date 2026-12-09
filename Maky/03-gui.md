# Návrh GUI – role 1

Základní vizuální podklad: [30 návrhů obrazovek](HypertenzeApp_GUI_30_nahledu_tym.docx). Následující specifikace je aktualizace návrhu, nikoli tvrzení o implementaci.

## Navigace
Přehled | Historie | Životospráva | Od lékaře. Nastavení je dostupné z přehledu.

| Obrazovka | Obsah |
|---|---|
| Přihlášení | Účet, heslo, MFA; bez hostovského režimu |
| Přehled | Poslední tlak/puls/čas, stav synchronizace, nové měření, průvodce a připomínky |
| Měření | Ruční vstup nebo BLE, validace, potvrzení lokálního uložení, dostupný příznak rytmu |
| Historie | Filtr období, graf, detail, stav synchronizace; pouze neodeslaný záznam lze smazat |
| Životospráva | Káva, energetické nápoje, slané jídlo, pohybová aktivita |
| Od lékaře | Individuální limity, doporučení, čas a stav přečtení; offline cache |
| Nastavení | Párování tlakoměru, oprávnění senzorů, připomínky, odhlášení |

Barvy hodnot vycházejí z individuálních limitů, nikoli pevných hranic; stav je vyjádřen také textem. Aplikace nevytváří diagnózy ani vlastní doporučení. Interní alerty se nezobrazují. Klinický postup při urgentní hodnotě a podrobnosti průvodce budou doplněny po konzultaci.

## GUI-31 – Pohybová aktivita
[Návrh obrazovky a alternativních stavů](GUI-31-aktivita.md). Číselné hodnoty jsou ilustrační.

## Doplnění podle společných požadavků
GUI-10 musí fungovat offline podle FP-A14/BP-13, s pokyny lékaře a informací o kontaktování zdravotnické pomoci. GUI-06: z karty Životospráva klepnout na energetický nápoj, vybrat množství, uložit (A-03); GUI-16 doplnit kávu. GUI-07: upozornění na nové doporučení bez zdravotních údajů. GUI-08: klid, manžeta, dvě měření. GUI-09: ráno a večer. GUI-12/21: zámek po 5 minutách. GUI-29 zůstává podmíněné backendem. GUI-31 je nový návrh k odsouhlasení, nikoli již schválená obrazovka.


## Úpravy čekající na sjednocení po revizi 7. 12. 2026

- **Měření a detail historie:** rozhodnout o poli poznámky pacienta a zobrazení seance dvou měření (včetně označení, které měření vstupuje do průměru).
- **Připomínky:** obrazovka nastavení musí vycházet z lékařem nastaveného režimu a data kontroly; dokud je API neposkytuje, nesmí aplikace zobrazovat smyšlený režim jako předepsaný.
- **Urgentní jednotlivé měření:** pacientovi zobrazit pouze týmově schválený bezpečnostní pokyn. Rozhodnutí, zda vzniká lékařský alert, zda se používá týdenní průměr a zda se cokoliv eskaluje, musí být jednotné s portálem/API.
- **Dny bez měření:** v portálu se objevují rozdílné hodnoty 3 a 14 dní; návrh mobilní aplikace má vycházet z jednotného potvrzeného nastavení, nikoli z pevně zakódované hodnoty.
- **Tep:** neuvádět barevné alarmové stavy podle tepu, dokud ER/API nebude obsahovat schválené limity.
- **Léky a hmotnost:** nejsou v aktuálním rozsahu mobilního GUI; případné obrazovky přidat až po týmovém rozhodnutí a doplnění API/ER.

GUI-31 (pohybová aktivita) zůstává samostatným návrhem k odsouhlasení; revize vyučujícího nemění jeho ilustrační charakter.

## Aktualizace GUI podle týmového dotazníku

- **Měření:** průvodce vždy vyžádá dvě měření za sebou a uloží obě; při neúplné dvojici vyzve k doplnění další hodnoty. Obě hodnoty budou viditelné v detailu seance.
- **Kalendář a připomínky:** lékař stanoví četnost/režim; pacient vybírá konkrétní dny v kalendáři. Při naplánování kontroly se automaticky připraví měření týden před ní. Upozornění na zmeškaný termín vychází z individuálního termínu a tolerance v řádu hodin.
- **Upozornění:** při vysokém výsledku aplikace zobrazí upozornění a doporučení kontaktovat lékaře; zohlední se také opakování vysokého výsledku a výrazný rozdíl mezi měřeními během dne. Týdenní přehled lze připravit/exportovat pro lékaře. Text a klinické prahy musí být schválené.
- **Poznámka:** obrazovka měření umožní připojit poznámku, která se zobrazí v historii a lékařském přehledu.
- **Léky a hmotnost:** doplnit evidenci léků pro lékaře a záznam hmotnosti upravitelný pacientem; obrazovky se navrhnou až po potvrzení datových polí a oprávnění.
- **Účet:** vlastní registrace a přihlášení. Aplikace musí počítat s pozdějším propojením účtu s NIS; průběh propojení zatím není specifikován.

Konkrétní limity tlaku/tepu, pravidlo týdenního průměru a text urgentních instrukcí nesmí být v GUI natvrdo bez odborného schválení.
\n\n### Minimální četnost a připomínky\nV kalendáři je jako základní režim nastaveno nejméně dva měřicí dny týdně; lékař může režim změnit podle pacienta. Každá seance obsahuje dvě měření za sebou. Při zmeškání termínu aplikace zobrazí tři upozornění podle plánu dodaného systémem. Konkrétní časování upozornění není v návrhu pevně stanoveno.\n