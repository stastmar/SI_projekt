# Revize konzistence návrhu — DB × use casy × GUI (HypertenzeApp)

**Datum:** 7. 12. 2026 · **Revidoval:** Trnka · **Rozsah:** ER v2 (`Ema/ER_databaze_Ema_v2.md`), WEB API v2 (`Ema/WEB_API_Ema_v2.md`), komponentový diagram (Ema), UC a SD diagramy (Maky, Sabi, Role4-S), GUI portálu (`Sabi/GUI_portal/*.png`), popis portálu a matice oprávnění (Sabi), požadavky a architektura mobilní aplikace (Maky).

Tým pracuje nadstandardně — rozhodnutí se zapisují s datem, artefakty na sebe odkazují, ER v2 i API v2 jsou pečlivě zdokumentované a `HistorieZmen` (stará i nová hodnota, důvod, kdo a kdy) je vzorová. O to důležitější je dotáhnout místa, kde se **jednotlivé role rozjely v koncepci**: především pravidla vzniku alertů existují ve dvou neslučitelných verzích a několik funkcí portálu nemá žádnou oporu v databázi ani v API.

---

## Přehled nálezů

| ID | Závažnost | Artefakty | Nález |
|----|-----------|-----------|-------|
| Z1 | zásadní | ER v2 + API v2 × SD_alert, GUI, popis portálu | Dvě neslučitelné koncepce vzniku alertů (jednotlivé měření vs. týdenní průměr; urgentní s eskalací vs. bez alertu) |
| Z2 | zásadní | `LimitAlertu` × GUI-05, popis portálu | Alerty z tepu nemají v DB žádné limity |
| Z3 | zásadní | UC portálu, GUI-03/08, popis portálu × DB, API, UC aplikace | Hmotnost a léky nemají tabulku, endpoint ani use case v aplikaci |
| Z4 | zásadní | UC portálu, GUI-05 × DB, API | Režim měření a datum prohlídky se nemají kam uložit |
| Z5 | zásadní | ER v2 + API v2 × SD_alert, GUI-04 | Eskalace alertu (stav Eskalován, zástupce) chybí ve stavovém diagramu i GUI |
| Z6 | zásadní | Komponentový diagram × DB `Uzivatel`, API `/auth/*` | Autentizace: externí poskytovatel identit (OIDC) vs. vlastní hesla a MFA v DB/API |
| S1 | střední | GUI-03/08 × DB, JSON, UC aplikace | Poznámka pacienta k měření není v DB a aplikace ji nesbírá |
| S2 | střední | GUI-03/05/08 × DB | Protokol „2 měření po sobě“ a vyřazení prvního měření nelze v DB reprezentovat |
| S3 | střední | Rozhodnutí týmu × GUI-05/07, SD_alert, popis portálu | „3 dny bez měření“ vs. výchozích „14 dní“ |
| S4 | střední | `Maky/diagramy/ER-diagram.png`, `WEB_API_Ema_usecase_v1.drawio` | Zastaralé artefakty v rozporu s ER v2 / API v2 |
| S5 | střední | API v2, komponentový diagram | Chybí plánovač pro časové alerty a eskalace |
| S6 | střední | UC integrátora × `NisSynchronizace` | Stav „pacient založen v NIS“ se nemá kam uložit |
| D1–D3 | drobné | viz níže | Dílčí nesrovnalosti |

---

## Zásadní nálezy

### Z1 — Dvě neslučitelné koncepce vzniku alertů

**Rozpor:** V návrhu existují vedle sebe dvě různá pravidla, kdy alert vzniká:

- **Ema (ER v2, Rozhodnutí týmu 12. 11., API v2):** typy *nad horním limitem*, *urgentní* (jedno měření ≥ 180/110), *pod dolním limitem*, *3 dny bez měření*; API vytváří alert **při příjmu měření** (krok 3 transakce). Urgentní alert se **eskaluje zástupci** po 2 h / ihned mimo ordinační dobu.
- **Sabi (SD_alert, GUI-02, GUI-05, popis portálu):** alert vzniká **jen z týdenního průměru** (tlaku nebo tepu), po **14 dnech** bez měření a při opakovaně nepravidelném rytmu; u jednotlivého měření ≥ 180/110 **alert lékaři nevzniká** — aplikace vyzve pacienta volat 155 (poznámka v SD_alert z konzultace s lékařem 26. 11.).

**Proč je to problém:** Nejde o detail — liší se spouštěč (jednotlivé měření × týdenní průměr), výchozí lhůta bez měření (3 × 14 dní), reakce na urgentní hodnotu (alert s eskalací × žádný alert) i množina typů (nepravidelný rytmus jen u Sabi). Konzultace z 26. 11. zřejmě změnila koncept, ale do ER v2 a API v2 (stav z 12. 11.) se už nepropsala. Podle toho, která verze platí, vypadá jinak schéma `Alert`/`LimitAlertu` i logika API.

**Doporučení:** Svolat krátké sjednocení: potvrdit verzi z konzultace 26. 11. jako závaznou, přepsat Rozhodnutí týmu, upravit API v2 (alerty z týdenního vyhodnocení, ne z příjmu měření) a v DB zvážit, zda urgentní eskalace zůstává (pokud alert pro lékaře u ≥ 180/110 nevzniká, sloupce `eskalovano_at`, `prideleno_lekar_id` a `Lekar.zastupce_lekar_id`, `ordinacni_doba` ztrácejí hlavní účel — viz Z5).

### Z2 — Alerty z tepu nemají v DB limity

**Rozpor:** GUI-05 má pole „Tep – alert z týdenního průměru (≤ / ≥): 55 / 100“ a popis portálu uvádí „když týdenní průměr tlaku **nebo tepu** překročí limity“. Tabulka `LimitAlertu` má jen tlakové sloupce (`cil_sys/dia`, `horni_sys/dia`, `dolni_sys/dia`, `urgentni_sys/dia`) — pro tep nic.

**Doporučení:** přidat `tep_min`, `tep_max` (případně obecnější model limitů parametr→min/max). Zkontrolovat i payload `PUT /pacienti/{id}/limity`.

### Z3 — Hmotnost a léky nemají tabulku, endpoint ani use case v aplikaci

**Rozpor:** UC portálu „Zapsat hmotnost a léky na hypertenzi“, GUI-03/08 (Hmotnost 92 kg s datem, Léky na tlak Ramipril 5 mg 1-0-0, Ostatní léky Ibuprofen) a popis portálu („ostatní léky si zapisuje **pacient v aplikaci**“). V ER v2 ale **žádná tabulka** pro hmotnost ani léky není, API v2 nemá endpoint a mobilní aplikace (UC, 01-pozadavky, lokální entity v 02-architektura) zápis léků vůbec nezná.

**Proč je to problém:** Funkce je rozkreslená ve třech artefaktech portálu (UC, 2× GUI, popis, matice oprávnění), ale nemá kudy do systému vstoupit ani kde být uložena. Díra prochází všemi vrstvami: DB, API, mobilní UC.

**Doporučení:** doplnit tabulky `Hmotnost` (pacient, hodnota, datum, zapsal) a `Lek` (pacient, nazev, davkovani, typ na tlak/ostatní, zapsal, platnost), endpointy a use case „Zapsat ostatní léky“ v aplikaci — nebo funkci z portálového návrhu vyřadit.

### Z4 — Režim měření a datum prohlídky se nemají kam uložit

**Rozpor:** UC portálu „Nastavit režim měření a datum prohlídky“, GUI-05 (režim „1× týdně ráno a večer (2 měření po sobě)“, „Příští prohlídka 2. 12. — 7 dní předem měřit ráno a večer“), hlavičky GUI-03/08. `LimitAlertu` ani jiná tabulka režim a datum prohlídky neukládá; API v2 endpoint nemá. Mobilní aplikace má přitom UC „Nastavit připomínky měření“ a „Zobrazit průvodce měřením“ — připomínky by měly z režimu lékaře vycházet, ale aplikace nemá jak ho načíst.

**Doporučení:** rozšířit `LimitAlertu` (verzovaný záznam) o `rezim_mereni` a `datum_prohlidky`, nebo samostatná tabulka `RezimMereni`; vystavit v `GET /pacienti/{id}/limity`.

### Z5 — Eskalace alertu chybí ve stavovém diagramu i v GUI

**Rozpor:** ER v2 definuje stavy alertu včetně **Eskalován** (`eskalovano_at`, `prideleno_lekar_id`) a API v2 celý eskalační mechanismus (zástupce, 2 h, `NastaveniSystemu.eskalace_alertu_minuty`). Stavový diagram SD_alert (Sabi) ani řetězec stavů v GUI-04 (Vytvořen → Odeslán lékaři → Zobrazen → Řeší se → Vyřešen) stav Eskalován vůbec nemají.

**Proč je to problém:** Stavový diagram je autoritativní popis životního cyklu — pokud eskalace platí, musí v něm být (odkud, kam, po jaké době); pokud neplatí (viz Z1), je v DB a API mrtvá logika. Souvisí přímo s rozhodnutím v Z1.

**Doporučení:** po sjednocení Z1 buď doplnit do SD_alert a GUI-04 stav Eskalován s přechody, nebo eskalační sloupce a logiku z ER/API odstranit.

### Z6 — Autentizace: poskytovatel identit vs. vlastní hesla v DB

**Rozpor:** Komponentový diagram (odsouhlasený týmem 12. 11.) zavádí externí komponentu **„Poskytovatel identit – OAuth 2.0 / OIDC + TOTP“**, u níž se přihlašují aplikace i portál a API jen ověřuje tokeny. Zároveň ale `Uzivatel` ukládá `hash_hesla` a `mfa_secret_sifrovany` a API v2 má vlastní `POST /auth/login`, `/auth/mfa/verify`, `/auth/refresh` (Argon2id, TOTP).

**Proč je to problém:** To jsou dvě různé architektury přihlašování. S OIDC poskytovatelem nemá API vlastní login endpointy a DB neukládá hesla (nanejvýš vazbu na externí identitu); s vlastní autentizací je komponenta v diagramu navíc.

**Doporučení:** rozhodnout jedno řešení a druhé odstranit; u OIDC nahradit sloupce hesel např. `idp_subject` identifikátorem.

---

## Střední nálezy

### S1 — Poznámka pacienta k měření

GUI-03 a GUI-08 zobrazují sloupec „Poznámka pacienta“ u měření („stres – zkouška“, „zapomněl ráno“, „2 energ. nápoje včera večer“). `MereniTlaku` ale žádnou poznámku nemá, JSON aplikace (`priklady/mereni.json`, lokální entita Měření) ji neposílá a v UC aplikace není, kde by ji pacient zadal (poznámku má jen životospráva). **Doporučení:** přidat `MereniTlaku.poznamka_pacienta`, pole v JSON a v obrazovce měření — nebo sloupec z GUI vyřadit.

### S2 — Protokol „2 měření po sobě“ nelze v DB reprezentovat

Režim předepisuje „2 měření po sobě“ a GUI-03/08 zobrazují dvojice (166/102 · 162/94) po ránu/večeru; poznámka pod GUI-08 navíc říká „první měření po zahájení režimu lze vyřadit“ z průměru. `MereniTlaku` ukládá izolovaná měření — chybí vazba na seanci/dvojici (např. `seance_id` nebo `poradi_v_seanci`) i příznak vyřazení z průměru. Výpočet „ráno 162/100 · večer 156/96“ potřebuje aspoň rozlišení ráno/večer. **Doporučení:** doplnit `seance_id`/`poradi` + `vyrazeno_z_prumeru`, nebo protokol zjednodušit.

### S3 — „3 dny bez měření“ vs. „14 dní“

Rozhodnutí týmu 12. 11. (bod 1) uvádí typ alertu „**3 dny** bez měření“; GUI-05 (pole „Alert, když pacient neměří: 14 dní“), GUI-07 (výchozí 14 dní), SD_alert i popis portálu pracují se **14 dny**. `LimitAlertu.dny_bez_mereni` je naštěstí konfigurovatelný, ale závazné texty si odporují ve výchozí hodnotě. **Doporučení:** sjednotit (zřejmě 14 dní dle konzultace) a opravit text rozhodnutí.

### S4 — Zastaralé artefakty v repozitáři

`Maky/diagramy/ER-diagram.png` je starý návrh (9 tabulek, int id, `LIMITY` bez horních/dolních/urgentních mezí, životospráva bez kávy, chybí `Uzivatel`, `PacientLekar`, `Zarizeni`, `AuditLog`, `NisSynchronizace`…) a přímo odporuje ER v2 (16 tabulek, UUID). README to přiznává („ponechán do ověření návaznosti“), ale před kompletací dokumentu je to časovaná bomba. Obdobně `WEB_API_Ema_usecase_v1.drawio` je jediný UC diagram API a neobsahuje limity, přiřazování pacientů ani audit z API v2. **Doporučení:** stale soubory smazat (historie je v Gitu) nebo přegenerovat podle v2.

### S5 — Chybí plánovač pro časové alerty a eskalace

Alerty z týdenního průměru, „X dní bez měření“ i eskalace po 2 hodinách vyžadují **časově spouštěné vyhodnocení**. API v2 ale vytváří alerty jen v transakci příjmu měření a komponentový diagram žádný plánovač u WEB API nemá (integrátor svůj časovač-aktéra má). **Doporučení:** doplnit plánovač (komponenta či vnitřní modul WEB API) do komponentového diagramu a popsat, kdo týdenní vyhodnocení a eskalace spouští.

### S6 — Stav „pacient založen v NIS“ se nemá kam uložit

UC integrátora obsahuje „Odeslat pacienta do NIS (FHIR Patient) «extend» [pacient v NIS ještě není]“. `NisSynchronizace` je ale vázaná jen na `mereni_id` — není kde evidovat, že pacient už v NIS existuje, případně výsledek jeho založení. **Doporučení:** příznak/tabulka synchronizace pacienta (např. `Pacient.nis_zalozen_at` nebo záznam v `NisSynchronizace` s typem entity).

---

## Drobné nálezy

- **D1 — Stav účtu:** GUI-07 ukazuje „čeká na aktivaci“ + Aktivní/Neaktivní; `Uzivatel.aktivni` je boolean — tři stavy do něj nevměstnáte. Zvážit enum.
- **D2 — „Upozornění na přihlášení“:** komponentový diagram posílá přes SMTP i „upozornění na přihlášení“ — v API, DB ani požadavcích tato funkce nikde jinde není popsána.
- **D3 — Energetické nápoje v týdenním souhrnu:** limit je týdenní (`max_energeticke_napoje_tyden` = 3), GUI-02 zobrazuje „9 (limit 3)“ za týden ✓, ale GUI-03 panel „Energ. nápoje 9 / limit 3“ bez uvedení období — drobnost prezentace, ať pacientovi nevznikne dojem denního limitu.

---

## Co je naopak konzistentní (a stojí za pochvalu)

- **`HistorieZmen`** ukládá starou i novou hodnotu, důvod, kdo a kdy — přesně odpovídá FP-P09, UC „Uložit změnu do historie záznamu“ i GUI („opraveno“, záložka Historie změn). Vzorové řešení.
- **Idempotence**: `MereniTlaku.id` = `measurementId` z aplikace, klientská UUID u aktivity a životosprávy, chování 201/200/409 v API — promyšlené napříč rolemi (JSON Maky ↔ API Ema ↔ ER).
- **Integrátor (Role4-S)**: SD i UC přesně sedí na `NisSynchronizace` (čeká/odesláno/chyba, 5 pokusů 1-5-15 min, výpadek > 1 h → e-mail) a na Rozhodnutí týmu bod 7 i `NastaveniSystemu` (perioda 15 min v GUI-07).
- **Matice oprávnění ↔ GUI ↔ API**: pacient v portálu jen čte (GUI-06 to i říká), admin nevidí zdravotní data (GUI-07 to připomíná), lékař jen své pacienty přes `PacientLekar`. Pěkně provázané.
- **Vazba pacient–lékař** se neukončuje mazáním, ale `platne_do` — konzistentní v ER, API i rozhodnutí.

---

## Shrnutí pro tým

Nejdůležitější je **Z1** — dokud platí dvě verze pravidel alertů, nelze dopsat ani DB, ani API, ani portál; všechna ostatní „alertová“ zjištění (Z2, Z5, S3, S5) se vyřeší jako důsledek tohoto rozhodnutí. Druhá priorita je **Z3 + Z4** (hmotnost, léky, režim měření) — funkce portálu bez datové opory. Z6 je rychlé rozhodnutí architektury přihlašování. S1–S6 jsou menší úpravy schématu a úklid artefaktů. Pochvala za disciplínu v zapisování rozhodnutí — právě díky ní šlo rozpory přesně datovat.
