---
tip: pojam
aliases: [continual validation, kontinuirana provera]
izvor: "National Academies of Sciences, Engineering, and Medicine (2024). Foundational Research Gaps and Future Directions for Digital Twins. The National Academies Press, zaključak 2-2. https://doi.org/10.17226/26894 TREBA PROVERITI formulaciju u originalu"
---
# Kontinuirana validacija (continual validation)

## Definicija
Kontinuirana validacija je vrsta [[Evaluacija|evaluacije]] [[Digitalni blizanac|digitalnog blizanca]] koja se ponavlja tokom celog njegovog rada: predikcije blizanca se redovno porede sa ponašanjem [[Fizički entitet|fizičkog entiteta]], a provera se ponavlja posle svake promene fizičkog entiteta, modela ili podataka.

## Primer
Rukovodilac održavanja u fabrici [[Orion Precizni Delovi]] odluči da vreteno mašine CNC-07 zameni pre planiranog servisa, i servisna firma ugradi rezervno vreteno. Blizanac vretena i dalje procenjuje istrošenost ležaja od 63%, jer nastavlja od stanja procenjenog pre zamene. Nedeljno poređenje pokaže da su izmerene vibracije mnogo niže od onih koje blizanac očekuje za istrošen ležaj, odnosno da se rezidual (razlika izmerenog i očekivanog, kao kod [[Detekcija anomalija|detekcije anomalija]]) naglo promenio. Blizanac se ponovo postavlja na stanje novog vretena i proverava, a tek tada se njegove procene opet koriste za odlučivanje.

## Napomene
- Uobičajene su tri provere: redovno poređenje predikcija i merenja (u primeru nedeljno), poređenje procena [[Preostali korisni vek|preostalog korisnog veka]] sa stvarnim otkazima uz proveru [[Kalibracija modela|kalibracije modela]], i ponovna provera posle svake poznate promene (u primeru zamena vretena).
- Validacija proverava da li model dovoljno dobro opisuje stvarnost za svoju namenu. Verifikacija proverava da li je model ispravno izračunat i programiran. Izveštaj Nacionalnih akademija traži da se obe, zajedno sa procenom neizvesnosti, ponavljaju tokom celog rada blizanca.
- Razlikuje se od [[Spoljašnja validacija|spoljašnje validacije]], koja proverava model jednom, na podacima druge ustanove, i od skupa za validaciju u mašinskom učenju.
- Razlikuje se od [[Praćenje modela u radu|praćenja modela u radu]] na dva načina. Praćenje čeka da metrike uspeha počnu da opadaju, a kontinuirana validacija se pokreće i na svaki poznat događaj (zamena vretena, nova verzija modela), pre nego što se pad vidi. Praćenje proverava model, a kontinuirana validacija i stanje blizanca: posle zamene je model ispravan, ali je stanje u blizancu pogrešno.
