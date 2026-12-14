# Databáze telemedicínského systému – hypertenze

Pracovní návrh role 3 (Ema), verze 3. Navazuje na návrh Sabi a JSON Maky.

## Tabulky

### Role
`id PK`, `nazev UNIQUE`, `popis`, `opravneni_json`.

### Uzivatel
`id PK`, `role_id FK`, `email UNIQUE`, `hash_hesla`, `mfa_zapnuto`, `mfa_secret_sifrovany`, `aktivni`, `posledni_prihlaseni`.

### Pacient
`id PK`, `uzivatel_id FK`, `jmeno`, `prijmeni`, `datum_narozeni`, `nis_identifikator`.

### Lekar
`id PK`, `uzivatel_id FK`, `jmeno`, `prijmeni`, `specializace`, `icp`.

### PacientLekar
`id PK`, `pacient_id FK`, `lekar_id FK`, `platne_od`, `platne_do`, `aktivni`.

### Zarizeni
`id PK`, `pacient_id FK`, `typ`, `vyrobce`, `model`, `identifikator`.

### MereniTlaku
`id PK / measurementId`, `pacient_id FK`, `zarizeni_id FK NULL`, `seance_id UUID`, `poradi_v_seanci SMALLINT`, `measured_at`, `systolic`, `diastolic`, `pulse`, `source`, `nepravidelny_rytmus`, `poznamka NULL`, `opraveno`, `verze`.

### Aktivita
`id PK`, `pacient_id FK`, `datum`, `kroky`, `aktivni_minuty`, `zdroj`, `klientske_uuid UUID UNIQUE`.

### ZaznamZivotospravy
`id PK`, `pacient_id FK`, `typ` (energetický nápoj / káva / slané jídlo), `mnozstvi` (počet kusů; u soli 1–3 = málo / středně / hodně), `jednotka`, `cas_zaznamu`, `poznamka`, `klientske_uuid UUID UNIQUE`.

### LimitAlertu
`id PK`, `pacient_id FK`, `cil_sys`, `cil_dia`, `horni_sys`, `horni_dia`, `dolni_sys`, `dolni_dia`, `dolni_tep`, `horni_tep`, `max_energeticke_napoje_tyden`, `platne_od`, `nastavil_lekar_id FK`, `urgentni_sys` (výchozí 180), `urgentni_dia` (výchozí 110), `dny_bez_mereni` (14).

### Alert
`id PK`, `pacient_id FK`, `mereni_id FK NULL`, `typ`, `zavaznost`, `stav`, `vytvoren_at`, `prideleno_lekar_id FK NULL`, `vyresil_lekar_id FK NULL`, `vyreseno_at NULL`, `poznamka NULL`. Povolené stavy: **Vytvořen, Odeslán lékaři, Zobrazen, Řeší se, Vyřešen, Zrušen**.

### Doporuceni
`id PK`, `pacient_id FK`, `lekar_id FK`, `alert_id FK NULL`, `kategorie`, `text`, `vytvoreno_at`, `precteno_at NULL`.

### RezimMereni
`id PK`, `pacient_id FK`, `nastavil_lekar_id FK`, `frekvence`, `dny_v_tydnu`, `ranni_mereni`, `vecerni_mereni`, `datum_kontroly`, `platne_od`, `platne_do NULL`, `verze`.

### Lek
`id PK`, `pacient_id FK`, `nazev`, `davkovani`, `typ` (hypertenze / ostatní), `zapsal_uzivatel_id FK`, `vytvoreno_at`, `upraveno_at`, `platne_od`, `platne_do NULL`.

### Hmotnost
`id PK`, `pacient_id FK`, `hmotnost_kg`, `zmereno_at`, `zapsal_lekar_id FK`, `poznamka NULL`.

### HistorieZmen
`id PK`, `tabulka`, `zaznam_id`, `sloupec`, `stara_hodnota`, `nova_hodnota`, `zmenil_uzivatel_id FK`, `zmeneno_at`, `duvod`.

### AuditLog
`id PK`, `uzivatel_id FK NULL`, `pacient_id FK NULL`, `akce`, `endpoint`, `cas`, `ip_adresa`.

### NisSynchronizace
`id PK`, `mereni_id FK`, `stav`, `pokusy`, `posledni_pokus_at`, `synchronizovano_at`, `fhir_resource_id`, `chyba`. Stav: **čeká / odesláno / chyba**.

### NastaveniSystemu
`klic PK`, `hodnota`, `popis NULL`. Slouží pro obecné provozní parametry. Tři pacientské připomínky po zmeškání individuálně naplánovaného měření jsou týmové pravidlo; přesné rozestupy zatím nejsou stanoveny. Parametr eskalace urgentního alertu na zástupce se nepoužívá.

## Klíčové návrhové zásady

- `MereniTlaku.id` je UUID převzaté z `measurementId` mobilní aplikace a má unikátní omezení; opakované doručení stejného měření je idempotentní.
- `measured_at` se ukládá s časovým pásmem (UTC).
- Hesla se ukládají pouze jako bezpečné hashe; tajemství MFA musí být šifrované, nikoliv prostý text.
- Přístup k údajům pacienta se ověřuje podle role a vazby `PacientLekar`.
- Opravy měření probíhají transakčně se zápisem do `HistorieZmen` a označením pro novou synchronizaci.
- Nové i lékařem opravené měření vytvoří či aktualizuje synchronizační úlohu se stavem `čeká` ve stejné databázové transakci.
- `Pacient.nis_identifikator` je navržen jako identifikátor pro `FHIR Patient.identifier`.
- Integrátor používá samostatný DB účet: SELECT na `Pacient`, `Zarizeni`, `MereniTlaku` (případně `Aktivita` po schválení) a SELECT/UPDATE na `NisSynchronizace`; nepovoluje se plošný zápis do zdravotních dat.
- Běžný tlakový alert vzniká z týdenního průměru ranních a večerních měření. Třídenní průměr lze použít jako komunikační výstup pro lékaře. Jednotlivá hodnota ≥ 180/110 mmHg vyvolá lokální pokyn volat 155, nikoli samostatný alert lékaři. Alert při chybějících měřeních vzniká po 14 dnech; opakovaný nepravidelný rytmus upozorní lékaře. Eskalace na zástupce lékaře se ruší.
- `NisSynchronizace` je pracovní návrh pro synchronizaci jednotlivých měření; integrátor má přímý, omezený přístup do databáze.
- `AuditLog` obsahuje přístupy k citlivým údajům a změny, s omezeným přístupem a retenční politikou.

## Rozhodnutí týmu (12. 11. 2026)

Odsouhlaseno všemi členkami týmu:

1. **Alerty:** běžný tlakový alert z týdenního průměru; lokální pokyn volat 155 při jednotlivé hodnotě ≥ 180/110; alert po 14 dnech bez měření; upozornění lékaři při opakovaném nepravidelném rytmu. Třídenní průměr lze použít pro komunikaci s lékařem. Převzetí = lékař klikne „Převzít“ → stav *Řeší se*. Eskalace na zástupce se ruší.
2. **Mazání a opravy:** zdravotní záznamy se nemažou; opravit je smí jen lékař s povinným důvodem a zápisem do `HistorieZmen`. Pacient smí smazat jen dosud neodeslaný záznam v aplikaci.
3. **Audit:** zapisuje se přihlášení, každé čtení zdravotních dat (detail, graf, export – otevření grafu = 1 záznam), každá změna a každý odmítnutý přístup (403).
4. **Doporučení:** aplikace je stahuje přes `GET /pacienti/{id}/doporuceni`, uchovává pro offline zobrazení a při prvním zobrazení pacientem nastaví `precteno_at` (`PATCH /doporuceni/{id}`).
5. **Aktivita:** denní souhrn kroků a aktivních minut ze senzorů telefonu (`zdroj = telefon`). **Životospráva:** `typ` (energetický nápoj / káva / slané jídlo), `mnozstvi` (počet kusů; u soli málo / středně / hodně).
6. **Tlakoměr:** identifikátor z párování se uloží do `Zarizeni.identifikator`; aplikace ho posílá jako `deviceId`, API podle něj dohledá `zarizeni_id`.
7. **Integrátor:** mapování dle Role4-S/25_Integrator_FHIR.docx (Patient, Observation, LOINC); do NIS se posílá jen měření tlaku a pulsu; 5 pokusů (1, 5, 15 min), při výpadku > 1 h e-mail administrátorovi. Životospráva do NIS (FP-I09) je mimo aktuální přenos.
8. **Tabulky a endpointy:** původně odsouhlaseno 16 tabulek; rozšířený návrh má 19 tabulek a endpointy API v2. Vazba pacient–lékař se nemaže, ale ukončí (`platne_do`).
9. **Doba uchování dat (NFP-16):** zatím otevřené – zeptat se na konzultaci 12. 11.; data v NIS se řídí pravidly nemocnice.
## Změny v2 a co ještě odsouhlasit

Původní návrh obsahoval zástupce lékaře a eskalaci urgentních alertů. Tyto prvky se podle konzultace s lékařem 26. 11. 2026 nepoužívají. Klinická pravidla jsou shrnuta v ../spolecny/Klinicka_pravidla_konzultace_2611.md. Datový model byl doplněn o tepové limity, seanci a pořadí měření, poznámku, individuální režim, léky a hmotnost. Otevřené body týmu jsou rozhodnuté (viz Rozhodnutí týmu). ER diagram v2 s datovými typy (PostgreSQL, všechna id UUID, časy TIMESTAMPTZ) je v ER_databaze_Ema_v3.drawio. Zbývá: rozsah FHIR přenosu (FP-I09) a retence dat (NFP-16) – ověřit na konzultaci. Původní soubor v1 zůstává zachován.

## Integritní omezení v3 (návrh)

- UNIQUE (pacient_id, seance_id, poradi_v_seanci), CHECK poradi_v_seanci IN (1,2); obě měření zůstávají samostatná.
- UNIQUE (mereni_id) v NisSynchronizace; při opravě se znovu nastaví čeká. Integrátor musí ověřit verzi měření před potvrzením synchronizace, aby souběžná oprava nezanikla.
- Index MereniTlaku(pacient_id, measured_at), index NisSynchronizace(stav), kontrola platnosti vazby PacientLekar.
- AuditLog.uzivatel_id může být NULL u neúspěšného přihlášení bez známé identity.
- Přesný model plánovaných termínů a připomínek zůstává k dopracování po potvrzení rozestupů.
