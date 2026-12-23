Tu so zapisani sestanki in pomembne odločitve. Pravila, ki trenutno veljajo, so v [[Specifikacija projekta]].

## Odločitve

| Datum | Odločitev | Zakaj | Kje |
| --- | --- | --- | --- |
| 16. 12. | Delamo igro UniPredict z napovedmi DA ali NE in navideznimi točkami, brez denarja in trgovanja. | Pravila so preprosta, celoten krog igre pa je izvedljiv do roka. | 1. sestanek |
| 16. 12. | Uporabljamo Python, Flask, PostgreSQL in Docker Compose. | Flask in Docker poznamo z vaj, vsi imamo enako okolje. | 1. sestanek |
| 16. 12. | Vsak ponedeljek vsi začnejo znova s 1000 točkami, sezona traja štiri tedne. | Slab teden nikogar ne izloči za dolgo. | dogovor 1.0 |
| 17. 12. | V `main` pišemo samo prek pull requesta z eno potrditvijo. | Drug član pregleda spremembo, `main` pa ostane delujoč. | [CONTRIBUTING](https://github.com/unipredict-rpo/unipredict/blob/main/CONTRIBUTING.md) |
| 18. 12. | Stanja dogodka so `open`, `closed` in `cancelled`, čas je zapisan v UTC. | Baza, API in strani uporabljajo iste vrednosti. | [#8](https://github.com/unipredict-rpo/unipredict/issues/8), [#12](https://github.com/unipredict-rpo/unipredict/issues/12) |
| 18. 12. | Rok za napoved je najpozneje ob začetku dogodka. Po prvi napovedi se vprašanje in rok ne spreminjata, prestavljen dogodek razveljavimo. | Vsi napovedujejo pod enakimi pogoji. | [#12](https://github.com/unipredict-rpo/unipredict/issues/12) |
| 19. 12. | Vložek je od 50 do 500 TUM po korakih 50. Negativno stanje po popravku izida ostane do ponedeljka. | Vložki so pregledni, točke pa se vedno ujemajo z izidi. | [#13](https://github.com/unipredict-rpo/unipredict/issues/13) |
| 20. 12. | Geslo ima vsaj 15 znakov, vzdevek od 3 do 20 znakov, prijava velja 24 ur. | Daljše geslo je varnejše. | [#11](https://github.com/unipredict-rpo/unipredict/issues/11) |
| 20. 12. | Lestvica študentov ob dobičku pokaže še točke, izbrati je mogoče teden ali sezono. | Študent vidi trenutni in skupni uspeh. | uskladitev 20. 12. |
| 20. 12. | Potrjen pull request združi avtor. Če tega ne naredi v enem dnevu, ga lahko združi Domen ali Radovan. | Potrjeno delo ne obstane. | [#57](https://github.com/unipredict-rpo/unipredict/pull/57) |
| 20. 12. | Novo potrjeno pravilo isti dan vpišemo na Wiki. | Wiki vedno pokaže, kaj velja. | dogovor 1.2 |
| 21. 12. | Po popravku izida lahko študent v minusu spet napoveduje, ko ima vsaj 50 TUM, in ne šele v ponedeljek. | Velja isto pravilo kot sicer, točke pa računamo sproti brez posebne tabele. | [#23](https://github.com/unipredict-rpo/unipredict/issues/23) |
| 23. 12. | Vrstni red dodatkov: iskanje dogodkov, predlogi študentov, dnevni bonus, nato naključni dogodki in grafi. | Tako je glasovala ekipa. | [[Specifikacija projekta]] |

## Zapisnik: prvi sestanek, 16. 12. 2026

- **Prisotni:** vsi člani
- **Sklepi:** delamo igro UniPredict, delo razdelimo po področjih, uporabimo Python, Flask, PostgreSQL in Docker.
- **Naslednji korak:** potrditev dogovora ekipe in dogovora o API.

## Uskladitev pred sprintom 1, 20. 12. 2026

Uskladitev je potekala pisno na Discordu. Do večera so odgovorili štirje člani od sedmih, vsi so se strinjali z osnovno različico in dopolnitvijo lestvice.

- **Osnovna različica** ostane taka, kot je v dogovoru.
- **Lestvica** ob dobičku pokaže še točke, izbrati je mogoče teden ali sezono.
- **Dodatki** po dosedanjih glasovih: iskanje dogodkov, nato izenačeno naključni dogodki, dnevni bonus in predlogi študentov. Glasujemo še do 23. 12.
- **Dogovor 1.2** je podlaga za sprint 1, ki traja od 20. do 27. 12.

## Konzultacije, 21. 12. 2026

- **Prisotni:** Domen, Tim in Vid
- **Povzetek:** profesor je potrdil, da je projekt ustrezen. Pomembni so predvsem uporaba orodij z vaj, sodelovanje, komunikacija in približno enaka aktivnost vseh.