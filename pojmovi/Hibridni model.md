---
tip: pojam
aliases: [hybrid model, hybrid physics-ML model, hibridno modelovanje, Hybrid Analysis and Modeling, HAM]
izvor: "Willard, J., Jia, X., Xu, S., Steinbach, M., Kumar, V. (2023). Integrating Scientific Knowledge with Machine Learning for Engineering and Environmental Systems. ACM Computing Surveys, 55(4), odeljak 3.4. https://doi.org/10.1145/3514228"
---
# Hibridni model (hybrid physics-ML model)

## Definicija
Hibridni model je [[AI tehnologija]] vrste [[Analiza sadržaja|analiza sadržaja]] u kojoj [[Model zasnovan na fizici|model zasnovan na fizici]] i model mašinskog učenja zajedno daju [[Predikcija|predikciju]] ponašanja [[Fizički entitet|fizičkog entiteta]], tako što model mašinskog učenja ispravlja ili zamenjuje deo fizičkog modela koji ne opisuje stvarnost dovoljno dobro.

## Primer
U [[Digitalni blizanac|digitalnom blizancu]] vretena mašine CNC-07 u fabrici [[Orion Precizni Delovi]] model zasnovan na fizici računa temperaturu kućišta vretena i na 12.000 obrtaja u minuti greši sistematski oko 4 °C. Model mašinskog učenja, učen na tri meseca očitavanja, predviđa samo razliku između izmerene i izračunate temperature, takozvani rezidual. Zbir dve procene na istoj brzini greši oko 0,8 °C.

## Napomene
- U primeru je prikazan najčešći oblik, učenje greške fizičkog modela (residual modeling). Drugi oblici zamenjuju deo jednačina modelom mašinskog učenja ili ugrađuju fizičke zakone u učenje. Kako model mašinskog učenja radi iznutra je crna kutija.
- AI tehnologija je deo naučen iz podataka. Fizički deo nije AI, ali određuje šta deo naučen iz podataka uopšte treba da nauči.
- Hibridni ne znači svaki model koji koristi podatke. Model zasnovan samo na podacima, bez fizičkih jednačina, nije hibridni model.
- Hibridni model je rešenje za [[Neslaganje modela i stvarnosti|neslaganje modela i stvarnosti]].
- Deo naučen iz podataka ispravlja grešku samo za uslove koje je video. Van njih važi [[Ekstrapolacija|ekstrapolacija]], pa ispravka može biti pogrešna i kada je fizički deo tačan.
- Razlika od [[Zamenski model|zamenskog modela]]: hibridni model uči iz merenja na stvarnoj mašini i ispravlja fizički model, a zamenski model uči iz simulacije i zamenjuje je bržim modelom.
