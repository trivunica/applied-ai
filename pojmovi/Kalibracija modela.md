
---
tip: pojam  
aliases: [Model calibration, Calibration]   
izvor: "Gneiting, T., Balabdaoui, F. i Raftery, A. E. (2007). Probabilistic forecasts, calibration and sharpness. Journal of the Royal Statistical Society: Series B, 69(2), 243–268. https://doi.org/10.1111/j.1467-9868.2007.00587.x"
---

# Kalibracija modela (Model calibration)

## Definicija

Kalibracija modela je [[Karakteristika|karakteristika]] [[AI tehnologija|AI tehnologije]] koja opisuje stepen statističke usklađenosti verovatnoća iskazanih u njenim [[Predikcija|predikcijama]] sa empirijskom učestalošću odgovarajućih ishoda.

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] proverava 100 istorijskih intervala predikcije broja prijavljenih slučajeva gripa sa nominalnim nivoom pokrivenosti od 90%. Ostvareni brojevi slučajeva nalaze se unutar 89 intervala, što pokazuje empirijsku pokrivenost blisku nominalnoj za posmatrani nivo. Pokrivenost od 60% bi, nasuprot tome, ukazivala na neodgovarajuću pokrivenost.

## Napomene

- Kalibracija opisuje statističku pouzdanost iskazanih verovatnoća, a ne garantuje mala odstupanja tačkastih prognoza od ostvarenih vrednosti.
- Kod [[Probabilistička prognoza|probabilističkih prognoza]] pokrivenost intervala predikcije je jedan od načina provere. Pokrivenost jednog nivoa nije dovoljna za zaključak o kalibraciji celokupne prediktivne raspodele.
- Uz kalibraciju treba razmatrati koncentrisanost prediktivne raspodele (sharpness), koja se može procenjivati širinom intervala predikcije.
- Dobra ukupna kalibracija ne garantuje odgovarajuću kalibraciju za pojedinačna područja ili horizonte prognoziranja.
- Kalibracija se proverava [[Evaluacija|evaluacijom]] skupa predikcija i ostvarenih ishoda, uključujući [[Retrospektivno testiranje|retrospektivno testiranje]].
- Postupak kalibrisanja modela može predstavljati [[Rešenje|rešenje]]. [[Promena raspodele podataka]] može narušiti prethodno utvrđenu kalibraciju modela.
- Neodgovarajuća kalibracija može uticati na procenu [[Rizik|rizika]] i [[Odluka|odluke]] zasnovane na predikcijama.