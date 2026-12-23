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
| Dogodek je vprašanje z odgovorom DA ali NE. Ima kategorijo, jasen kriterij, rok za napoved in čas začetka. | Izid je mogoče nedvoumno določiti. |
| Rok za napoved je najpozneje ob začetku dogodka, lahko je tudi enak. Po roku študent do vnosa izida vidi »čaka na izid«. | Nihče ne napoveduje, ko se dogodek že odvija. |
| Po prvi napovedi se vprašanje in rok ne spreminjata več. | Vsi napovedujejo pod enakimi pogoji. |
| Kategorij je pet: Fakulteta, Študentsko življenje, Šport, Vreme in Kultura. Seznam je stalen. | Igra je namenjena študentom. |
| Vprašanja ustvari administrator. Izbira dogodke z negotovim izidom. | Predlogi študentov potrebujejo še pregled in potrjevanje. |
| Študent ima pri dogodku eno napoved, ki je po oddaji (potrditvi) ne more več spremeniti. | Igra je poštena za vse. |
| Izid po roku vnese administrator in doda vir ali kratko pojasnilo. | Za resnične dogodke. |
| Administrator ne napoveduje, ni na lestvici in nima fakultete. Ustvari se z začetnimi podatki. | Pozna in vnaša izide. |
| Pravilna napoved podvoji zastavljene točke, pri napačni jih študent izgubi. Na dogodek lahko zastavi od 50 do 500 točk po korakih 50, vendar ne več, kot jih ima. Kdor ima manj kot 50 točk, počaka na nov teden. | Pravilo je preprosto razložiti in preveriti. |
| Sezona traja štiri tedne. Vsak študent začne vsak ponedeljek s 1000 točkami. Prva sezona je od 21. 12. do 17. 1. Točke v aplikaciji imenujemo TUM. | Vsi začnejo enako, slab teden pa nikogar ne izloči za dolgo. |
| Skupni rezultat je seštevek tedenskih dobičkov in izgub (končno stanje tedna minus 1000). Po njem razvrstimo študente. | Kdor ne igra, ne dobi prednosti zaradi tedenskih 1000 točk. |
| Dogodek šteje v teden, v katerem je rok za napoved, tudi če je izid vnesen pozneje. Napovedujemo samo dogodke tekočega tedna. | Vedno je jasno, iz katerega tedna so zastavljene točke. |
| Razveljavljen dogodek nikomur ne prinese točk, točke se povrnejo. | Dogodek lahko odpade ali nima jasnega izida. |
| Prestavljen dogodek razveljavimo, točke vrnemo in po potrebi ustvarimo novega. Dogodka, ki že ima izid, ne razveljavimo, izid pa lahko popravimo. | Stare napovedi se ne prenašajo na drug termin. |
| Če po popravku izida stanje pade pod 0, tako ostane. Novo napoved študent lahko odda, ko ima spet vsaj 50 TUM. | Že oddanih napovedi ne brišemo, nov teden pa začne znova s 1000. |
| Izbrišemo lahko samo dogodek brez napovedi, drugega razveljavimo. | Napovedi študentov ne smejo izginiti iz zgodovine. |
| Točke sproti izračunamo iz napovedi in izidov, posebne tabele točk ni. | Dvojno točkovanje ni mogoče, popravek izida pa sam popravi lestvico. |
| Študenta z enakimi točkami si delita mesto: 1, 2, 2, 4. | Vrstni red po imenu ne bi bil pošten. |
| Fakultete na lestvici po fakultetah primerjamo po povprečju skupnega rezultata na člana z vsaj eno napovedjo. Na lestvici so fakultete z vsaj tremi takimi člani. | Velika fakulteta nima prednosti, en sam uspešen igralec pa ne odloči lestvice. |
| Fakulteto študent izbere ob registraciji in je pozneje ne spreminja. | S točkami ne more prestopiti k boljši fakulteti. |
| Igra nima denarja, žetonov, trgovanja ali nagrad. | Uporabljamo samo navidezne točke brez denarne vrednosti. |

### Točke na lestvici

Lestvica študentov pokaže točke in zraven dobiček ali izgubo za izbrano obdobje: teden ali sezono.

- **Teden:** točke so končno stanje tedna, torej 1000 in dobiček.
- **Sezona:** točke so seštevek končnih stanj tednov, dobiček pa seštevek tedenskih dobičkov.
- Vsak ponedeljek se stanje začne znova s 1000, staro stanje se ne prenese.
- Za vse štejemo enako število tednov. Teden brez napovedi ali pred registracijo šteje kot 1000 točk in dobiček 0.
- Štejejo samo dogodki z izidom. Vrstni red po točkah in po dobičku je zato vedno enak.

Točke za igranje so ločene od točk na lestvici. Na profilu študent vidi, koliko jih ima ta teden še na voljo.

Primer ene sezone: Marko v 2. tednu ne igra, Eva se registrira v 3. tednu. V tabeli so končna stanja, v oklepaju je dobiček.

| Teden | Ana | Marko | Eva |
| --- | --- | --- | --- |
| 1 | 1300 (+300) | 1100 (+100) | 1000 (0) |
| 2 | 900 (−100) | 1000 (0) | 1000 (0) |
| 3 | 1500 (+500) | 1200 (+200) | 1800 (+800) |
| 4 | 800 (−200) | 1400 (+400) | 0 (−1000) |
| **Sezona** | **4500 (+500)** | **4700 (+700)** | **3800 (−200)** |

Vrstni red je Marko, Ana, Eva. Pri lestvici fakultet primerjamo povprečni dobiček.

### Hibridni pristop

| Vrsta dogodka | Primer | Izid potrdi | Kdaj |
| --- | --- | --- | --- |
| Resnični | Ali bo Slovenija zmagala? | Administrator | Prva različica |
| Naključni | Ali bo izžrebana rdeča? | Naključni generator | Možen dodatek |
| Podatkovni | Ali bo jutri temperatura nad 10 °C? | Samodejno prek zunanjega API | Možen dodatek |

## Primeri dogodkov

Uporabimo jih lahko tudi kot testne podatke.

| Vprašanje | Kriterij in vir | Rok za napoved |
| --- | --- | --- |
| Ali bo 9. 1. 2027 ob 12.00 v Mariboru več kot 0 °C? | Izmerjena temperatura na spletni strani ARSO | 8. 1. ob 20.00 |

## Prva različica

| Funkcija | Končana je, ko | Član |
| --- | --- | --- |
| Uporabniški račun | Se študent registrira, izbere fakulteto, se prijavi in odjavi. | Ema |
| Dogodki | Administrator dogodek ustvari in uredi, študent vidi seznam in podrobnosti. | Vid in Ema |
| Kategorije | Je dogodke mogoče prikazati po kategoriji. | Ema |
| Napovedi | Študent zastavi točke in odda DA ali NE samo do roka, ponovna oddaja ni mogoča. | Vid |
| Izidi | Administrator vnese ali popravi izid oziroma dogodek razveljavi. | Vid |
| Točke in lestvici | Se po vnosu izida posodobita lestvici študentov in fakultet, pri študentih je mogoče izbrati teden ali sezono. | Tim |
| Profil | Študent vidi svoje podatke, točke in zgodovino napovedi. | Ema in Tim |

Pri profilu Ema pripravi osebne podatke in spremembo gesla, Tim pa točke, zgodovino in statistiko. Strani za vse funkcije izdela Dragiša, poti API in klice s strani Rene.

Neprijavljen obiskovalec vidi začetno stran, seznam dogodkov in podrobnosti. Za napoved, profil in lestvici se mora prijaviti.

Pravila za račun in prijavo:

- Geslo ima vsaj 15 znakov.
- Vzdevek ima od 3 do 20 znakov.
- V vzdevku so dovoljene črke, številke in podčrtaj, brez presledkov.
- Prijava velja 24 ur oziroma dokler se uporabnik sam ne odjavi.

Ni vključeno: stave za denar, zasebne lige, mobilna aplikacija, prilagoditev za telefon in objava na javnem strežniku.

## Dodatki

Dodatkov ne začnemo pred 3. 1. in samo, če celoten krog igre deluje. Vrstni red je po glasovih ekipe do 20. 12. zvečer, glasujemo še do 23. 12.

| Mesto | Dodatek | Kaj pomeni |
| --- | --- | --- |
| 1 | Iskanje dogodkov | Študent dogodek poišče po besedilu, sem spada tudi filter po stanju in fakulteti. |
| 2–4 | Naključni dogodki | Izid določi naključni generator, zato je dogodkov vedno dovolj in je izid znan takoj po roku. |
| 2–4 | Dnevni bonus | Za vsak dan obiska +50 TUM za igranje. Bonus se k dobičku ne šteje, tedenska izguba na lestvici pa je takrat največ 1000. |
| 2–4 | Predlogi študentov | Študent predlaga dogodek, administrator ga potrdi ali zavrne. |
| 5 | Grafi | Na primer dobiček po tednih na profilu. |
| 6 | Več sezon | Po koncu sezone se začne nova, na lestvici je tudi prikaz za ves čas. |
| 7 | Dosežki | Značke, na primer za pet pravilnih napovedi zapored. |
| 8 | Samodejni izidi | Izid pridobimo iz zunanjega vira, na primer za vreme. |

Kvot ne načrtujemo, ker bi zapletle pravila in izračun točk. Pri enakem številu glasov začnemo z dodatkom, ki ga je lažje izvesti.

# 3. Tehnologije in zgradba

Po potrebi se še dogovorimo.

| Področje | Izbira | Zakaj | Član |
| --- | --- | --- | --- |
| Backend | Python, Flask | Poznamo ga iz naloge 04. | Vsi razen Dragiše |
| Videz | HTML, CSS, Bootstrap, Jinja | Gotovi gradniki za enoten videz. | Dragiša |
| Interaktivnost | JavaScript, JSON | Stran podatke dobi prek API. | Rene |
| Baza | PostgreSQL, SQLAlchemy, Alembic | Zanesljivi podatki in sledljive spremembe tabel. | Radovan |
| API | REST, Swagger (OpenAPI) | Opis API smo spoznali pri nalogi 02; Postman je neobvezen. | Rene |
| Okolje | Docker Compose, GitHub Actions | Vsi imamo enako okolje, testi tečejo samodejno. | Domen |
| Testi in koda | pytest, Git, Sphinx | Elementi s prejšnjih vaj in testi za Python. | Vsi |

## Kako so deli povezani


Ob vsakem delu je ime odgovornega člana.

```mermaid
flowchart TD
    A["Strani HTML · Dragiša, klici API v JavaScriptu · Rene"]
    B["Flask REST API (JSON) · Rene"]
    C["Uporabniki · Ema"]
    D["Dogodki in napovedi · Vid"]
    E["Točke in lestvice · Tim"]
    F["SQLAlchemy in PostgreSQL · Radovan"]
    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    E --> F
```

Okolje: Docker in GitHub Actions – Domen.

To je ena aplikacija v dveh vsebnikih: Flask in PostgreSQL. Jinja pripravi ogrodje strani, JavaScript pa vse podatke pridobi prek API. API samo pokliče funkcije Eme, Vida in Tima, pravil igre ne ponavlja.

**Primer, oddaja napovedi DA:** študent klikne gumb na strani (Dragiša), JavaScript pošlje zahtevo na API (Rene), preverita se prijava (Ema) ter rok, zastavek in napoved (Vid), podatki se shranijo (Radovan). Ko je izid znan, se izračunajo točke (Tim). Ta tok mora prvi delovati v celoti.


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

Stanja dogodka so odprt, zaključen in razveljavljen, v kodi pa `open`, `closed` in `cancelled`. Po roku strežnik napovedi ne sprejema več, tudi če je stanje še odprto. Zastavljene točke so v polju `stake`. Teden določimo iz roka dogodka, začetek sezone pa je v nastavitvah, zato posebna tabela ni potrebna. Tabele spreminja samo Radovan.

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
- Vsi datumi in časi so zapisani v formatu ISO 8601, v časovnem pasu UTC, z oznako `Z` na koncu, na primer `2026-12-21T12:00:00Z`.
- Identiteta prijavljenega uporabnika se pridobi iz seje.
- Napake se vračajo v enotni obliki JSON.
- Stanja dogodkov so `open`, `closed` in `cancelled`.
- Zastavek mora biti večkratnik števila 50, najmanj 50 in največ 500 točk (TUM).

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
    "question": "Ali bo jutri deževalo?",
    "criterion": "Uradni podatki ARSO.",
    "category_id": 1,
    "category_name": "Vreme",
    "deadline": "2027-02-19T12:00:00Z",
    "starts_at": "2027-02-19T14:00:00Z",
    "created_at": "2026-12-18T10:00:00Z",
    "status": "open",
    "yes_percent": 60
  }
]
```
Polje `starts_at` predstavlja čas začetka dogodka, polje `created_at` pa čas ustvarjanja dogodka.

Rok za oddajo napovedi (`deadline`) mora biti pred začetkom dogodka (`starts_at`) ali enak času začetka dogodka.

Vsi časovni podatki so zapisani v formatu ISO 8601 (UTC) z oznako Z.

Polje category_name omogoča neposreden prikaz imena kategorije na strani.

Polje yes_percent predstavlja odstotek odgovorov DA. Odstotek odgovorov NE se izračuna kot 100 - yes_percent.

V začetni različici API-ja je odstotek testna vrednost. Kasneje se izračuna iz dejanskih napovedi.

### PUT /api/events/{id}/prediction

Oddaja napovedi za izbrani dogodek.

Dostop: prijavljen študent.

Primer zahteve:

`PUT /api/events/1/prediction`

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
  "event_id": 1,
  "answer": "DA",
  "stake": 200,
  "created_at": "2026-12-18T12:30:00Z"
}
```

ID uporabnika se pridobi iz seje in ga uporabnik ne pošilja v zahtevi.

Možne napake:

- `400` – neveljavni podatki, odgovor ni DA ali NE oziroma zastavek ni večkratnik števila 50 med 50 in 500 točkami.
- 401 – uporabnik ni prijavljen.
- 403 – uporabnik nima pravice do oddaje napovedi.
- 404 – dogodek ne obstaja.
- 409 – rok je potekel, napoved je že oddana ali uporabnik nima dovolj točk.

### Nadaljnje usklajevanje

- Način upravljanja sej in zaščita CSRF se uskladita z Emo.
- Podrobnosti preostalih API poti se dopolnjujejo med razvojem.
- API se dokumentira tudi v Swaggerju.

Trenutni začasni odgovori API-ja so namenjeni razvoju in povezovanju uporabniškega vmesnika. Začasna prijava še ne preverja uporabnika v podatkovni bazi, napovedi pa se še ne shranjujejo. Dejanske funkcionalnosti bodo vključene v naslednjih fazah razvoja.

### Mape v repozitoriju

Predlog: po potrebi se dopolni.

| Mapa ali datoteka | Član |
| --- | --- |
| app/templates, app/static/css | Dragiša |
| app/static/js | Rene |
| app/services/auth.py, categories.py, event_list.py | Ema |
| app/services/events.py, predictions.py | Vid |
| app/services/scoring.py, statistics.py | Tim |
| app/models, app/database, migrations | Radovan |
| app/api | Rene |
| Dockerfile, compose.yaml, .env.example, .github/workflows | Domen |
| docs (Sphinx) | Radovan |
| tests | Vsak za svoj del, usklajuje Domen |
| README.md | Domen, dopolnjujejo vsi |