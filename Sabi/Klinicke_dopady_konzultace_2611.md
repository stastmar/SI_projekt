# Klinické dopady do webového portálu a alertů

Tento doplněk sjednocuje návrh webového portálu a stavový diagram alertu se zápisem konzultace s lékařem z 26. 11. 2026. Úplná pravidla a trasování požadavků jsou v [společném klinickém přehledu](../spolecny/Klinicka_pravidla_konzultace_2611.md).

## Alerty

| Událost | Požadované chování |
|---|---|
| Běžný tlakový alert | Vzniká z týdenního průměru ranních a večerních měření. Třídenní průměr je přijatelný jako výstup pro komunikaci s lékařem, nikoliv jako náhrada týdenního alertu. |
| Jednotlivý tlak ≥ 180/110 mmHg | Pacientská aplikace ihned vyzve pacienta volat 155, i bez příznaků. Alert lékaři nevzniká; lékař hodnotu uvidí v týdenním výstupu. |
| Chybějící měření | Klinický alert lékaři po 14 dnech bez měření. |
| Opakovaný nepravidelný rytmus | Upozornění lékaři. |

Urgentní alert lékaři i jeho eskalace na zástupce lékaře se ruší (potvrzeno týmem 16. 12.). Nepoužívá se ani předání po 2 hodinách, ani předání mimo ordinační dobu. Platné stavy alertu jsou: Vytvořen, Odeslán lékaři, Zobrazen, Řeší se, Vyřešen a Zrušen.

## Zobrazení v portálu

- Interní alerty a jejich detail jsou určeny přiřazenému lékaři; pacient je v mobilní aplikaci nevidí.
- Detail alertu eviduje typ, závažnost, čas vytvoření, pacienta, související měření a stav.
- Lékař alert otevře, převezme (stav Řeší se) a vyřeší s poznámkou. Zrušení chybného/neplatného alertu vyžaduje důvod.
- Týdenní výstup pro lékaře obsahuje po dnech měření s časy a poznámkami, přehled energetických nápojů a soli a orientační statistiku.
- Historické výstupy umožňují porovnání jednotlivých týdnů.
- Přehled pacienta zahrnuje hmotnost upravovanou lékařem podle posledního vážení a léky; léky na hypertenzi zapisuje lékař, ostatní léky pacient.

## Oddělení od týmových připomínek

Tři připomínky po zmeškaném individuálně naplánovaném měření jsou samostatné týmové provozní rozhodnutí. Přesné časové rozestupy nejsou určeny. Nejde o klinický alert a nenahrazují 14denní upozornění lékaři.

## Stav dokumentace

Soubor Sabi/SD_alert.drawio je aktualizován podle těchto pravidel. Starší textový popis alertu a rastrový náhled je nutné při nejbližší úpravě portálových podkladů nahradit nebo obnovit podle tohoto doplňku a společného klinického přehledu. Tento dokument je návrhový podklad; neprokazuje implementaci ani provedené testování.
