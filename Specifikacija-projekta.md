# 1. Projekt in cilji

UniPredict je spletna igra, v kateri študenti napovedujejo izide dogodkov z DA ali NE. Za pravilne napovedi dobijo točke zase in za svojo fakulteto ter tekmujejo na dveh lestvicah.

Aplikacija mora delovati do 7. 1. 2027, projekt oddamo 10. 1. 2027, rok je 11. 1. 2027 ob 14.00.

## Cilji

Projekt je uspešen, če dosežemo teh pet ciljev:

1. Do 7. 1. deluje celoten krog igre: registracija, napoved, izid, točke in lestvica.
2. Aplikacija se na drugem računalniku zažene samo po navodilih, z ukazom `docker compose up --build`.
3. Nov uporabnik se registrira in odda prvo napoved v treh minutah brez pomoči.
4. Točke na lestvici se ujemajo z ročnim izračunom, tudi po popravku izida.
5. Delo vsakega člana je razvidno iz table, commitov in pull requestov.

# 2. Pravila in obseg

## Pravila igre

| Pravilo | Zakaj tako |
| --- | --- |
| Dogodek je vprašanje z odgovorom DA ali NE. Ima kategorijo, jasen kriterij in rok za napovedi. | Izid je mogoče nedvoumno določiti. |
| Teme so fakulteta in študentsko življenje, pozneje lahko tudi šport, vreme, kultura in teme za naključna vprašanja. | Igra je namenjena študentom. |
| Vprašanja ustvari administrator. Izbira dogodke z negotovim izidom. | Predlogi študentov potrebujejo še pregled in potrjevanje. |
| Študent ima pri dogodku eno napoved, ki je po oddaji (potrditvi) ne more več spremeniti. | Igra je poštena za vse. |
| Izid po roku vnese administrator in doda vir ali kratko pojasnilo. | Za resnične dogodke. |
| Administrator ne napoveduje in ni na lestvici. | Pozna in vnaša izide. |
| Pravilna napoved podvoji zastavljene točke, pri napačni jih študent izgubi. Na dogodek lahko zastavi največ 500 točk, vendar ne več, kot jih ima. Če izgubi vse, počaka na nov teden. | Pravilo je preprosto razložiti in preveriti. |
| Sezona traja štiri tedne. Vsak študent začne vsak ponedeljek s 1000 točkami. Prva sezona je od 21. 12. do 17. 1. | Vsi začnejo enako, slab teden pa nikogar ne izloči za dolgo. |
| Skupni rezultat je seštevek tedenskih dobičkov in izgub (končno stanje tedna minus 1000). Po njem razvrstimo študente. | Kdor ne igra, ne dobi prednosti zaradi tedenskih 1000 točk. |
| Dogodek šteje v teden, v katerem je rok za napoved, tudi če je izid vnesen pozneje. Napovedujemo samo dogodke tekočega tedna. | Vedno je jasno, iz katerega tedna so zastavljene točke. |
| Razveljavljen dogodek nikomur ne prinese točk, točke se povrnejo. | Dogodek lahko odpade ali nima jasnega izida. |
| Izbrišemo lahko samo dogodek brez napovedi, drugega razveljavimo. | Napovedi študentov ne smejo izginiti iz zgodovine. |
| Točke sproti izračunamo iz napovedi in izidov, posebne tabele točk ni. | Dvojno točkovanje ni mogoče, popravek izida pa sam popravi lestvico. |
| Študenta z enakimi točkami si delita mesto: 1, 2, 2, 4. | Vrstni red po imenu ne bi bil pošten. |
| Fakultete na lestvici po fakultetah primerjamo po povprečju skupnega rezultata na člana z vsaj eno napovedjo. Na lestvici so fakultete z vsaj tremi takimi člani. | Velika fakulteta nima prednosti, en sam uspešen igralec pa ne odloči lestvice. |
| Fakulteto študent izbere ob registraciji in je pozneje ne spreminja. | S točkami ne more prestopiti k boljši fakulteti. |
| Igra nima denarja, žetonov, trgovanja ali nagrad. | Uporabljamo samo navidezne točke brez denarne vrednosti. |

### Hibridni pristop

| Vrsta dogodka | Primer | Izid potrdi | Kdaj |
| --- | --- | --- | --- |
| Resnični | Ali bo Slovenija zmagala? | Administrator | Prva različica |
| Naključni | Ali bo izžrebana rdeča? | Naključni generator | Prvi dodatek |
| Podatkovni | Ali bo jutri temperatura nad 10 °C? | Samodejno prek zunanjega API | Zadnji dodatek |

## Primeri dogodkov

Uporabimo jih lahko tudi kot testne podatke.

| Vprašanje | Kriterij in vir | Rok za napoved |
| --- | --- | --- |
| Ali bo 9. 1. 2027 ob 12.00 v Mariboru več kot 0 °C? | Izmerjena temperatura na spletni strani ARSO | 8. 1. ob 20.00 |

## Prva različica

| Funkcija | Končana je, ko | Član |
| --- | --- | --- |
| Uporabniški račun | Se študent registrira, izbere fakulteto, se prijavi in odjavi. | 2 |
| Dogodki | Administrator dogodek ustvari in uredi, študent vidi seznam in podrobnosti. | 3 in 2 |
| Kategorije | Je dogodke mogoče prikazati po kategoriji. | 2 |
| Napovedi | Študent zastavi točke in odda DA ali NE samo do roka, ponovna oddaja ni mogoča. | 3 |
| Izidi | Administrator vnese ali popravi izid oziroma dogodek razveljavi. | 3 |
| Točke in lestvici | Se po vnosu izida posodobita lestvici študentov in fakultet. | 4 |
| Profil | Študent vidi svoje podatke, točke in zgodovino napovedi. | 2 in 4 |

Pri profilu član 2 pripravi osebne podatke in spremembo gesla, član 4 pa točke, zgodovino in statistiko. Strani za vse funkcije izdela član 1, poti API in klice s strani član 6.

Neprijavljen obiskovalec vidi začetno stran, seznam dogodkov in podrobnosti. Za napoved, profil in lestvici se mora prijaviti.

Prvi priporočeni dodatek: naključni dogodki. Dodatkov ne začnemo pred 3. 1. in samo, če celoten krog igre deluje.

Ostali možni dodatki po vrsti, ko prva različica deluje: predlogi študentov, iskanje po besedilu, grafi, tedenska lestvica, kvote, več sezon, podatkovni dogodki s samodejnim pridobivanjem izidov. Če dodamo kvote, se kvota zaklene ob oddaji napovedi in shrani skupaj z njo.

Ni vključeno: stave za denar, zasebne lige, mobilna aplikacija, prilagoditev za telefon in objava na javnem strežniku.

# 3. Tehnologije in zgradba

Po potrebi se še dogovorimo.

| Področje | Izbira | Zakaj | Član |
| --- | --- | --- | --- |
| Backend | Python, Flask | Poznamo ga iz naloge 04. | 2–7 |
| Videz | HTML, CSS, Bootstrap, Jinja | Gotovi gradniki za enoten videz. | 1 |
| Interaktivnost | JavaScript, JSON | Stran podatke dobi prek API. | 6 |
| Baza | PostgreSQL, SQLAlchemy, Alembic | Zanesljivi podatki in sledljive spremembe tabel. | 5 |
| API | REST, Swagger (OpenAPI) | Opis API smo spoznali pri nalogi 02; Postman je neobvezen. | 6 |
| Okolje | Docker Compose, GitHub Actions | Vsi imamo enako okolje, testi tečejo samodejno. | 7 |
| Testi in koda | pytest, Git, Sphinx | Elementi s prejšnjih vaj in testi za Python. | Vsi |

## Kako so deli povezani

Številka pomeni odgovornega člana.

```mermaid
flowchart TD
    A["Strani HTML · 1, klici API v JavaScriptu · 6"]
    B["Flask REST API (JSON) · 6"]
    C["Uporabniki · 2"]
    D["Dogodki in napovedi · 3"]
    E["Točke in lestvice · 4"]
    F["SQLAlchemy in PostgreSQL · 5"]
    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    E --> F
```

Okolje: Docker in GitHub Actions – član 7.

To je ena aplikacija v dveh vsebnikih: Flask in PostgreSQL. Jinja pripravi ogrodje strani, JavaScript pa vse podatke pridobi prek API. API samo pokliče funkcije članov 2, 3 in 4, pravil igre ne ponavlja.

**Primer, oddaja napovedi DA:** študent klikne gumb na strani (1), JavaScript pošlje zahtevo na API (6), preverita se prijava (2) ter rok, zastavek in napoved (3), podatki se shranijo (5). Ko je izid znan, se izračunajo točke (4). Ta tok mora prvi delovati v celoti.

## Tabele v bazi

Zgled: po potrebi se dopolni.

| Tabela | Polja |
| --- | --- |
| faculties | id, name, short_name |
| users | id, email, username, password_hash, role, faculty_id |
| categories | id, name |
| events | id, question, criterion, category_id, deadline, status, result, result_source, created_by |
| predictions | id, user_id, event_id, answer, stake, created_at |

### Povezave med tabelami

```mermaid
erDiagram
    FACULTIES ||--o{ USERS : ima
    USERS ||--o{ PREDICTIONS : odda
    USERS ||--o{ EVENTS : ustvari
    CATEGORIES ||--o{ EVENTS : vsebuje
    EVENTS ||--o{ PREDICTIONS : ima
```

E-naslov in vzdevek sta enkratna, prav tako par uporabnik in dogodek v tabeli predictions.

Stanja dogodka so odprt, zaključen in razveljavljen. Po roku strežnik napovedi ne sprejema več, tudi če je stanje še odprto. Zastavljene točke so v polju stake. Teden določimo iz roka dogodka, začetek sezone pa je v nastavitvah, zato posebna tabela ni potrebna. Tabele spreminja samo član 5.

**Začetni podatki:** fakultete, kategorije in prvi administrator se ustvarijo z enim ukazom. Administratorjevo geslo je v datoteki .env, ki je ne objavimo. Med testnimi podatki so samo izmišljeni uporabniki.

## Dogovor o API

| Metoda in pot | Kaj naredi | Kdo |
| --- | --- | --- |
| POST /api/auth/register | Ustvari račun | Gost |
| POST /api/auth/login | Prijava | Gost |
| POST /api/auth/logout | Odjava | Prijavljen |
| GET /api/profile | Prikaže podatke | Prijavljen |
| PATCH /api/profile | Spremeni vzdevek ali geslo | Prijavljen |
| GET /api/profile/statistics | Točke, uspešnost in zgodovina | Študent |
| GET /api/faculties | Seznam fakultet | Vsi |
| GET /api/categories | Seznam kategorij | Vsi |
| GET /api/events?category=2 | Seznam dogodkov, po želji samo ena kategorija | Vsi |
| GET /api/events/{id} | Podrobnosti dogodka | Vsi |
| POST /api/events | Ustvari dogodek | Administrator |
| PATCH /api/events/{id} | Uredi dogodek | Administrator |
| DELETE /api/events/{id} | Izbriše dogodek | Administrator |
| PUT /api/events/{id}/prediction | Odda napoved in zastavljene točke | Študent |
| PUT /api/events/{id}/result | Vnese ali popravi izid | Administrator |
| POST /api/events/{id}/cancel | Razveljavi dogodek | Administrator |
| GET /api/leaderboards/students | Lestvica študentov | Prijavljen |
| GET /api/leaderboards/faculties | Lestvica fakultet | Prijavljen |

### Statusne kode

| Koda | Pomen |
| --- | --- |
| 200 | Uspešna zahteva |
| 400 | Napačni podatki |
| 401 | Uporabnik ni prijavljen |
| 403 | Uporabnik nima pravice |
| 404 | Zahtevani vir ne obstaja |
| 409 | Zahteva ni dovoljena v trenutnem stanju |

Primeri napake 409: oddaja po roku, ponovna oddaja napovedi ali premalo točk.

### Splošna pravila API-ja

- Podatki se izmenjujejo v formatu JSON.
- Content-Type: application/json.
- Datumi in časi so zapisani v formatu ISO 8601.
- Identiteta prijavljenega uporabnika se pridobi iz seje.
- Napake se vračajo v enotni obliki JSON.

Primer odgovora ob napaki:

```json
{
    "error": "Opis napake"
}
```

### POST /api/auth/login

Prijava uporabnika.

Dostop: neprijavljen uporabnik.

Primer zahteve:

```json
{
    "email": "student@example.com",
    "password": "test123"
}
```

Primer uspešnega odgovora (200):

```json
{
    "id": 1,
    "username": "student1",
    "email": "student@example.com",
    "role": "student",
    "faculty_id": 1
}
```

Možne napake:

- 400 – napačni ali manjkajoči podatki.
- 401 – napačni prijavni podatki.

### GET /api/events

Pridobivanje seznama dogodkov.

Dostop: vsi uporabniki.

Neobvezen parameter:

- category – ID kategorije za filtriranje dogodkov.

Primer zahteve:

`GET /api/events?category=1`

Primer uspešnega odgovora (200):

```json
[
    {
        "id": 1,
        "question": "Ali bo uspešnost na zimskih izpitih presegla 70 %?",
        "criterion": "Zimsko izpitno obdobje",
        "category_id": 1,
        "category_name": "Izpiti",
        "deadline": "2027-02-19T23:59:00",
        "status": "active",
        "yes_percent": 64
    }
]
```

Polje category_name omogoča neposreden prikaz imena kategorije na strani.

Polje yes_percent predstavlja odstotek odgovorov DA. Odstotek odgovorov NE se izračuna kot 100 - yes_percent.

V začetni različici API-ja je odstotek testna vrednost. Kasneje se izračuna iz dejanskih napovedi.

### PUT /api/events/{id}/prediction

Oddaja napovedi za izbrani dogodek.

Dostop: prijavljen študent.

Primer zahteve:

`PUT /api/events/12/prediction`

```json
{
    "answer": "DA",
    "stake": 200
}
```

Primer uspešnega odgovora (200):

```json
{
    "id": 1,
    "user_id": 1,
    "event_id": 12,
    "answer": "DA",
    "stake": 200,
    "created_at": "2026-12-21T12:00:00"
}
```

ID uporabnika se pridobi iz seje in ga uporabnik ne pošilja v zahtevi.

Možne napake:

- 400 – neveljavni podatki.
- 401 – uporabnik ni prijavljen.
- 403 – uporabnik nima pravice do oddaje napovedi.
- 404 – dogodek ne obstaja.
- 409 – rok je potekel, napoved je že oddana ali uporabnik nima dovolj točk.

### Nadaljnje usklajevanje

- Način upravljanja sej in zaščita CSRF se uskladita s članom 2.
- Najmanjši dovoljeni zastavek se uskladi s članom 4.
- Podrobnosti preostalih API poti se dopolnjujejo med razvojem.
- API se dokumentira tudi v Swaggerju.

### Mape v repozitoriju

Predlog: po potrebi se dopolni.

| Mapa ali datoteka | Član |
| --- | --- |
| app/templates, app/static/css | 1 |
| app/static/js | 6 |
| app/services/auth.py, categories.py, event_list.py | 2 |
| app/services/events.py, predictions.py | 3 |
| app/services/scoring.py, statistics.py | 4 |
| app/models, app/database, migrations | 5 |
| app/api | 6 |
| Dockerfile, compose.yaml, .env.example, .github/workflows | 7 |
| docs (Sphinx) | 5 |
| tests | Vsak za svoj del, usklajuje 7 |
| README.md | 7, dopolnjujejo vsi |