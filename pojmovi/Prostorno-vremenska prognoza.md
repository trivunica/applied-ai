
---
tip: pojam
aliases: [Spatiotemporal forecast, Spatio-temporal forecast, Spatiotemporal forecasting]
izvor: "Capone, V., Casolaro, A. i Camastra, F. (2025). Spatio-temporal prediction using graph neural networks: A survey. Neurocomputing, 643, 130400. https://doi.org/10.1016/j.neucom.2025.130400"
---

# Prostorno-vremenska prognoza (Spatiotemporal forecast)

## Definicija

Prostorno-vremenska prognoza je [[Predikcija|predikcija]] budućih vrednosti ili stanja pojave na različitim prostornim lokacijama, uz uvažavanje prostornih i vremenskih zavisnosti u podacima.

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] na kraju pete nedelje koristi istorijske epidemiološke podatke i povezanost područja A, B i C za prognoziranje nedeljnog broja prijavljenih slučajeva gripa. Za šestu nedelju sistem prognozira 120, 80 i 50 slučajeva u područjima A, B i C. Poliklinika koristi prognoze kao jedan od ulaza pri planiranju kapaciteta za preglede.

## Napomene

- Prognoza se može odnositi na jedan ili više budućih vremenskih trenutaka ili perioda.
- Ulazni podaci mogu se predstaviti [[Prostorno-vremenski graf|prostorno-vremenskim grafom]].
- Ne zahteva određenu metodu: može se dobiti statističkim metodama ili primenom [[Grafovska neuronska mreža|grafovske neuronske mreže]] uz vremensko modelovanje.
- Prognoza ukupnog broja obolelih u populaciji bez prostorne dimenzije nije prostorno-vremenska prognoza.
- Može biti tačkasta ili [[Probabilistička prognoza|probabilistička]].
- Nosi [[Neizvesnost|neizvesnost]] i može biti ulaz u [[Odluka|odluku]]. Uspešno prognoziranje ne dokazuje uzročno-posledične odnose.