Stran povzema, kdo kaj dela in do kdaj. Trenutno stanje nalog je vedno na [projektni tabli](https://github.com/orgs/unipredict-rpo/projects/1).

## Ekipa in vloge

| Član | Račun GitHub | Skupina | Področje | Pregleduje kodo |
| --- | --- | --- | --- | --- |
| Dragiša | `Drag1sa` | Frontend | dizajn in strani, urejanje predstavitve | Rene |
| Ema | `KrEma21` | Backend | uporabniki, varnost, seznam dogodkov, navodila za uporabnike | Vid |
| Vid | `vidkooo` | Backend | dogodki, napovedi in izidi | Ema |
| Tim | `Mit171` | Backend | točke, lestvici, statistika, vodenje sistemskega testa | Radovan |
| Radovan | `rasabralovic` | Operations | podatkovna baza, Sphinx, urejanje poročila | Domen |
| Rene | `Rene38-v8` | Operations | API, klici s strani, Swagger, specifikacija | Dragiša |
| Domen | `domensoos` | Operations | vodenje projekta, Docker, GitHub, samodejni testi | Tim |

Stolpec »Pregleduje kodo« pove, čigavo kodo član pregleda. Ob odsotnosti je tudi njegov namestnik.

Vodja projekta je Domen, njegov namestnik je Radovan. Pomembne odločitve sprejmemo skupaj.

## Mejniki

| Obdobje | Mejnik | Cilj, ki ga na koncu preverimo |
| --- | --- | --- |
| 16.–19. 12. | Priprava | vsi zaženejo aplikacijo z bazo, pravila in dogovor o API so potrjeni |
| 20.–27. 12. | Sprint 1 | študent se prijavi, vidi dogodke in odda napoved, točke se pravilno izračunajo iz testnih izidov |
| 28. 12.–2. 1. | Sprint 2 | administrator vnese izid, lestvici in statistika se posodobita, vse funkcije prve različice so končane |
| 3.–7. 1. | Sprint 3 | celoten krog igre deluje, sistemski test je uspešen, večje napake so odpravljene |
| 8.–10. 1. | Zaključek | poročilo in predstavitev sta končana, projekt je oddan |

Rok za oddajo je 11. 1. 2027 ob 14.00.

## Časovni načrt

| Delo | 16.–19. 12. | 20.–23. 12. | 24.–27. 12. | 28.–30. 12. | 31. 12.–2. 1. | 3.–7. 1. | 8.–10. 1. |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Docker, GitHub, osnovna baza | ● |   |   |   |   |   |   |
| Dogovor o API, specifikacija | ● |   |   |   |   |   |   |
| Gradniki in strani | ● | ● | ● | ● | ● | ● |   |
| Prijava in profil |   | ● | ● |   |   |   |   |
| Dogodki in napovedi |   | ● | ● |   |   |   |   |
| Izračun točk |   | ● | ● |   |   |   |   |
| Izidi |   |   |   | ● |   |   |   |
| Lestvici in statistika |   |   | ● | ● | ● |   |   |
| Povezava strani z API |   | ● | ● | ● | ● | ● |   |
| Sistemski test in popravki |   |   |   |   |   | ● |   |
| Poročilo in predstavitev |   |   |   |   |   | ● | ● |
| Končna izdaja in oddaja |   |   |   |   |   |   | ● |

Natančen prikaz po nalogah je na tabli v pogledu **Časovni načrt**.

## Razčlenitev dela (WBS)

### 1. Priprava, 16.–19. 12.

| Št. | Naloga | Odgovoren | Rok | Na tabli |
| --- | --- | --- | --- | --- |
| 1.1 | Repozitorij, osnovna zgradba, zaščita veje main | Domen | 18. 12. | [#1](https://github.com/unipredict-rpo/unipredict/issues/1) |
| 1.2 | Docker s Flaskom in PostgreSQL | Domen | 18. 12. | [#4](https://github.com/unipredict-rpo/unipredict/issues/4) |
| 1.3 | Tabla, naloge, vloge in Discord | Domen | 19. 12. | [#6](https://github.com/unipredict-rpo/unipredict/issues/6) |
| 1.4 | Modeli, povezave in prva migracija | Radovan | 19. 12. | [#7](https://github.com/unipredict-rpo/unipredict/issues/7) |
| 1.5 | Dogovor o API in začasni odgovori | Rene | 19. 12. | [#8](https://github.com/unipredict-rpo/unipredict/issues/8) |
| 1.6 | Specifikacija v Wikiju | Rene | 19. 12. | [#9](https://github.com/unipredict-rpo/unipredict/issues/9) |
| 1.7 | Vizualni načrt in skupni gradniki | Dragiša | 19. 12. | [#10](https://github.com/unipredict-rpo/unipredict/issues/10) |
| 1.8 | Pravila za vloge in pravice | Ema | 18. 12. | [#11](https://github.com/unipredict-rpo/unipredict/issues/11) |
| 1.9 | Pravila in stanja dogodkov | Vid | 18. 12. | [#12](https://github.com/unipredict-rpo/unipredict/issues/12) |
| 1.10 | Pravila točkovanja in ročno izračunan primer | Tim | 19. 12. | [#13](https://github.com/unipredict-rpo/unipredict/issues/13) |

### 2. Sprint 1, 20.–27. 12.

| Št. | Naloga | Odgovoren | Rok | Na tabli |
| --- | --- | --- | --- | --- |
| 2.1 | Registracija, prijava, odjava in pravice | Ema | 23. 12. | [#14](https://github.com/unipredict-rpo/unipredict/issues/14) |
| 2.2 | API za uporabnike in klici s strani | Rene | 23. 12. | [#15](https://github.com/unipredict-rpo/unipredict/issues/15) |
| 2.3 | Začetna stran, prijava in profil | Dragiša | 23. 12. | [#16](https://github.com/unipredict-rpo/unipredict/issues/16) |
| 2.4 | Samodejni testi v GitHub Actions | Domen | 23. 12. | [#17](https://github.com/unipredict-rpo/unipredict/issues/17) |
| 2.5 | Funkcije za dostop do podatkov | Radovan | 23. 12. | [#18](https://github.com/unipredict-rpo/unipredict/issues/18) |
| 2.6 | Ustvarjanje, urejanje in brisanje dogodkov | Vid | 22. 12. | [#19](https://github.com/unipredict-rpo/unipredict/issues/19) |
| 2.7 | Oddaja napovedi z zastavkom in onemogočanje sprememb | Vid | 27. 12. | [#20](https://github.com/unipredict-rpo/unipredict/issues/20) |
| 2.8 | API za dogodke in napovedi ter klici s strani | Rene | 27. 12. | [#21](https://github.com/unipredict-rpo/unipredict/issues/21) |
| 2.9 | Strani za dogodke in napovedi | Dragiša | 27. 12. | [#22](https://github.com/unipredict-rpo/unipredict/issues/22) |
| 2.10 | Izračun točk po tednih in stanje točk | Tim | 26. 12. | [#23](https://github.com/unipredict-rpo/unipredict/issues/23) |
| 2.11 | Profil in sprememba gesla | Ema | 27. 12. | [#24](https://github.com/unipredict-rpo/unipredict/issues/24) |
| 2.12 | Preizkus osnovnega toka igre | Domen | 27. 12. | [#25](https://github.com/unipredict-rpo/unipredict/issues/25) |
| 2.13 | Seznam in podrobnosti dogodkov | Ema | 26. 12. | [#26](https://github.com/unipredict-rpo/unipredict/issues/26) |

### 3. Sprint 2, 28. 12.–2. 1.

| Št. | Naloga | Odgovoren | Rok | Na tabli |
| --- | --- | --- | --- | --- |
| 3.1 | Testni podatki in omejitve v bazi | Radovan | 29. 12. | [#27](https://github.com/unipredict-rpo/unipredict/issues/27) |
| 3.2 | Vnos in popravek izida, razveljavitev | Vid | 30. 12. | [#28](https://github.com/unipredict-rpo/unipredict/issues/28) |
| 3.3 | Lestvici študentov in fakultet | Tim | 29. 12. | [#29](https://github.com/unipredict-rpo/unipredict/issues/29) |
| 3.4 | Statistika in zgodovina napovedi | Tim | 2. 1. | [#30](https://github.com/unipredict-rpo/unipredict/issues/30) |
| 3.5 | Kategorije in filter dogodkov | Ema | 2. 1. | [#31](https://github.com/unipredict-rpo/unipredict/issues/31) |
| 3.6 | API za izide, lestvice in statistiko ter klici s strani | Rene | 2. 1. | [#32](https://github.com/unipredict-rpo/unipredict/issues/32) |
| 3.7 | Strani za lestvice, statistiko in administracijo | Dragiša | 2. 1. | [#33](https://github.com/unipredict-rpo/unipredict/issues/33) |
| 3.8 | Sphinx in opis arhitekture | Radovan | 2. 1. | [#34](https://github.com/unipredict-rpo/unipredict/issues/34) |
| 3.9 | Seznam preizkusov | Tim | 2. 1. | [#35](https://github.com/unipredict-rpo/unipredict/issues/35) |
| 3.10 | Navodila za razvijalce | Domen | 2. 1. | [#36](https://github.com/unipredict-rpo/unipredict/issues/36) |

### 4. Sprint 3, 3.–7. 1.

| Št. | Naloga | Odgovoren | Rok | Na tabli |
| --- | --- | --- | --- | --- |
| 4.1 | Vodenje sistemskega testa, sodelujejo vsi | Tim | 5. 1. | [#37](https://github.com/unipredict-rpo/unipredict/issues/37) |
| 4.2 | Integracijski testi in Swagger | Rene | 5. 1. | [#38](https://github.com/unipredict-rpo/unipredict/issues/38) |
| 4.3 | Popravki in enoten videz strani | Dragiša | 7. 1. | [#39](https://github.com/unipredict-rpo/unipredict/issues/39) |
| 4.4 | Varnostni testi in popravki | Ema | 7. 1. | [#40](https://github.com/unipredict-rpo/unipredict/issues/40) |
| 4.5 | Povezava izidov s točkami in popravki | Vid | 7. 1. | [#41](https://github.com/unipredict-rpo/unipredict/issues/41) |
| 4.6 | Usklajevanje popravkov | Domen | 7. 1. | [#42](https://github.com/unipredict-rpo/unipredict/issues/42) |
| 4.7 | Testi baze in osnutek poročila | Radovan | 7. 1. | [#43](https://github.com/unipredict-rpo/unipredict/issues/43) |

### 5. Zaključek, 8.–10. 1.

| Št. | Naloga | Odgovoren | Rok | Na tabli |
| --- | --- | --- | --- | --- |
| 5.1 | Navodila za uporabnike | Ema | 8. 1. | [#44](https://github.com/unipredict-rpo/unipredict/issues/44) |
| 5.2 | Zagon iz svežega klona na drugem računalniku | Tim | 8. 1. | [#45](https://github.com/unipredict-rpo/unipredict/issues/45) |
| 5.3 | Urejanje skupinskega poročila | Radovan | 9. 1. | [#46](https://github.com/unipredict-rpo/unipredict/issues/46) |
| 5.4 | Urejanje predstavitve PPTX | Dragiša | 9. 1. | [#47](https://github.com/unipredict-rpo/unipredict/issues/47) |
| 5.5 | Končna izdaja in oddaja | Domen | 10. 1. | [#48](https://github.com/unipredict-rpo/unipredict/issues/48) |

## Kako delamo

Razvijamo iterativno in inkrementalno: po vsakem sprintu deluje več aplikacije. Iz Scruma uporabljamo sprinte s ciljem, iz Kanbana pa tablo, na kateri ima vsak v delu največ dve nalogi.

Pravila za veje, commite in pregled kode so v datoteki [CONTRIBUTING.md](https://github.com/unipredict-rpo/unipredict/blob/main/CONTRIBUTING.md), navodila za zagon pa v [README.md](https://github.com/unipredict-rpo/unipredict/blob/main/README.md).

Usklajujemo se sproti pisno na Discordu, klic ali sestanek imamo samo po potrebi. Sklepe zapišemo na stran [[Zapisniki in odločitve]].
