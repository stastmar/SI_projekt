# Týmová rozhodnutí – HypertenzeApp

## Výsledek vyplněného dotazníku

Tento dokument shrnuje odpovědi z týmového dotazníku. Neuvádí účastníky, protože nebyli poskytnuti.

| Oblast | Rozhodnutí |
|---|---|
| Upozornění na tlak | Týdenní přehled; upozornění pacientovi při vysokém výsledku, při opakování vysokého výsledku při dalším měření a při výrazném rozdílu mezi měřeními v jednom dni. Pacient dostane doporučení kontaktovat lékaře. Týdenní přehled lze exportovat pro lékaře. |
| Chybějící měření | Upozornění vychází z individuálně naplánovaného termínu. Vznikne po uplynutí tolerance v řádu hodin; nejde o pevnou hranici 3 nebo 14 dní. |
| Tepová frekvence | Ukládají se dolní a horní limity. |
| Režim měření | Lékař určuje režim a četnost; pacient si v kalendáři vybírá konkrétní dny. Při naplánování kontroly se automaticky naplánuje měření týden před ní. |
| Dvě měření | Při každé plánované seanci se provedou dvě měření za sebou. Obě hodnoty se uloží. Pokud nejsou dvě platná měření, pacient provede další měření. |
| Poznámka | Pacient může přidat poznámku k měření; ukládá se a je dostupná lékaři. |
| Léky | Aplikace eviduje léky pro potřeby lékaře. |
| Hmotnost | Aplikace eviduje hmotnost a pacient ji může upravovat. |
| Přihlášení | Vlastní registrace a přihlášení, nikoli OIDC. |
| NIS | Pacient může nejprve používat lokální účet v aplikaci; lékař jej následně propojí se záznamem pacienta v NIS. Technický způsob propojení není určen. |
| Automatické kontroly | Kontrola chybějících měření poběží automaticky pomocí plánované úlohy (scheduler). |

## Otevřené upřesnění před implementací

1. Klinické hranice vysokého tlaku a tepu, definice výrazného rozdílu a přesný text upozornění musí potvrdit lékař.
2. Je třeba určit přesný výpočet týdenního přehledu.
3. Je třeba určit přesnou toleranci po plánovaném termínu (zatím pouze „několik hodin“).
4. Je třeba definovat, zda se pro průměr používají obě měření, nebo existuje schválené pravidlo pro vyřazení. Obě hodnoty se každopádně uchovávají.
5. Je třeba potvrdit přesné pokyny pro měření, zejména klidový režim a čas vůči užití léků a aktivitě.
6. Ema/API/DB musí doplnit odpovídající pole, endpointy a oprávnění; včetně exportu týdenního přehledu.
7. Integrátor a tým musí specifikovat bezpečné propojení lokálního účtu s identitou v NIS.

## Dopady do dokumentace

- Požadavky a případy užití: aktualizovat alerty, režim měření, seance, poznámky, léky, hmotnost a registraci.
- Architektura a datový model: doplnit plán měření, seance, limity tepu, poznámky, léky, hmotnost a návaznost na NIS.
- GUI: doplnit kalendář, dvojici měření, pacientská upozornění, poznámky, léky a hmotnost.
- Testy: doplnit testy pro seance, plánování, scheduler, upozornění, oprávnění a propojení účtu.

**Poznámka:** jde o zaznamenání týmových funkčních odpovědí. Nejde o klinické schválení konkrétních limitů ani o potvrzení, že současné API/DB tyto funkce již podporují.
