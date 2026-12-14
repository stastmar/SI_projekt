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

Barvy hodnot vycházejí z individuálních limitů, nikoli pevných hranic; stav je vyjádřen také textem. Aplikace nevytváří diagnózy ani vlastní doporučení. Interní alerty se nezobrazují. Při jednotlivém tlaku ≥ 180/110 průvodce zobrazí pokyn ihned volat 155, i bez příznaků; urgentní interní alert se odešle lékaři. Pacientský průvodce obsahuje 5 minut klidu vsedě s opřenými zády a upozornění na 30 minut bez fyzické námahy.

## GUI-31 – Pohybová aktivita
[Návrh obrazovky a alternativních stavů](GUI-31-aktivita.md). Číselné hodnoty jsou ilustrační.

## Doplnění podle společných požadavků
GUI-10 musí fungovat offline podle FP-A14/BP-13, s pokyny lékaře a informací o kontaktování zdravotnické pomoci. GUI-06: z karty Životospráva klepnout na energetický nápoj, vybrat množství, uložit (A-03); GUI-16 doplnit kávu. GUI-07: upozornění na nové doporučení bez zdravotních údajů. GUI-08: klid, manžeta, dvě měření. GUI-09: ráno a večer. GUI-12/21: zámek po 5 minutách. GUI-29 zůstává podmíněné backendem. GUI-31 je nový návrh k odsouhlasení, nikoli již schválená obrazovka.


## Úpravy čekající na sjednocení po revizi 7. 12. 2026

- **Měření a detail historie:** rozhodnout o poli poznámky pacienta a zobrazení seance dvou měření (včetně označení, které měření vstupuje do průměru).
- **Připomínky:** obrazovka nastavení musí vycházet z lékařem nastaveného režimu a data kontroly; dokud je API neposkytuje, nesmí aplikace zobrazovat smyšlený režim jako předepsaný.
- **Urgentní jednotlivé měření:** při hodnotě ≥ 180/110 mmHg zobrazit pacientovi pokyn ihned volat 155 a současně vytvořit urgentní interní alert pro lékaře. Eskalace na zástupce se nepoužívá. Běžný tlakový alert se vyhodnocuje z týdenního průměru.
- **Dny bez měření:** klinický alert lékaři po 14 dnech bez měření; tři pacientské připomínky po zmeškaném individuálním termínu jsou samostatná týmová logika.
- **Tep:** neuvádět barevné alarmové stavy podle tepu, dokud ER/API nebude obsahovat schválené limity.
- **Léky a hmotnost:** mobilní aplikace může umožnit pacientovi evidovat ostatní léky podle API oprávnění; léky na hypertenzi spravuje lékař. Hmotnost je součástí lékařského přehledu a upravuje ji lékař; pacient ji v mobilní aplikaci neupravuje.

GUI-31 (pohybová aktivita) zůstává samostatným návrhem k odsouhlasení; revize vyučujícího nemění jeho ilustrační charakter.

## GUI podle lékařské konzultace

- **Průvodce měřením:** krok za krokem vysvětlí přípravu, nasazení tlakoměru a provedení měření. Před měřením zobrazí pokyn k pěti minutám klidu vsedě s opřenými zády a upozornění, že půl hodiny před měřením nemá pacient vykonávat fyzickou námahu. Součástí je časomíra na 5 minut.
- **Dvojice měření:** měření probíhá ráno a večer před užitím léků. Aplikace provede dvě měření po sobě s odstupem 1–2 minut a uloží obě hodnoty.
- **Kalendář a připomínky:** zobrazuje pokyn lékaře, četnost měření a datum kontroly. Režim nastavuje lékař individuálně; nejméně 7 dní před kontrolou se plánuje měření ráno a večer. Kalendář ukazuje týdenní a měsíční přehled splněných měření.
- **Chybějící měření:** klinický alert lékaři nastává po 14 dnech bez měření. Tři připomínky po zmeškaném individuálním termínu jsou samostatná týmová připomínková logika; jejich rozestupy nejsou určeny. Lékařský zápis stanoví běžně měření alespoň jednou týdně a individuální režim, nikoliv minimum dvou dnů týdně.
- **Kritická hodnota:** při tlaku ≥ 180/110 aplikace zobrazí pokyn, aby pacient ihned volal 155; současně je informován lékař urgentním alertem.
- **Poznámky a výstup:** pacient může přidat poznámku k měření (jak se cítí, stres, užité léky a okolnosti). Lékařský týdenní výstup obsahuje denní měření s časy a poznámkami, energetické nápoje, sůl a orientační statistiku.
- **Historie a přehled:** pacient může zobrazit historii a týdenní souhrny. Lékařský portálový přehled zahrnuje hmotnost (zapisuje/upravuje lékař) a léky; léky na hypertenzi zapisuje lékař, ostatní léky pacient. Mobilní aplikace nesmí pacientovi nabídnout úpravu hmotnosti ani léků na hypertenzi.

Klinické hodnoty a pokyny se přebírají z konfigurace/API a schváleného textu; GUI je samo nedefinuje.

