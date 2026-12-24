---
tip: pojam
aliases: [asymmetric scoring function, asymmetric error metric, PHM08 score]
izvor: "Saxena, A., Goebel, K., Simon, D., Eklund, N. (2008). Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation. International Conference on Prognostics and Health Management (PHM08). TREBA PROVERITI formulu u originalu"
---
# Asimetrična metrika greške (asymmetric scoring function)

## Definicija
Asimetrična metrika greške je [[Metrika uspeha|metrika uspeha]] [[Prognoza|prognoze]] koja grešku u jednom smeru kažnjava više nego grešku iste veličine u suprotnom smeru, prema razlici u posledicama tih grešaka.

## Primer
[[Digitalni blizanac]] vretena mašine CNC-07 u fabrici [[Orion Precizni Delovi]] procenjuje [[Preostali korisni vek|preostali korisni vek]]. Rukovodilac održavanja planira zamenu vretena prema toj proceni. Ako je procena kasna (blizanac kaže 9 dana, a vreteno otkaže sedmog), otkaz pre planirane zamene košta 9.200 EUR: oštećenje alata i ugovorna kazna za dane kašnjenja naloga N-2417. Ako je procena rana (blizanac kaže 7 dana, a vreteno bi izdržalo 9), gubitak je najviše 1.900 EUR neiskorišćenog veka. Zato metrika kasnu procenu od dva dana kažnjava više nego ranu procenu od dva dana.

## Napomene
- Na takmičenju PHM 2008 kazna za kasnu procenu rasla je kao e^(d/10) − 1, a za ranu kao e^(−d/13) − 1, gde je d procenjeni minus stvarni preostali vek: d > 0 znači kasnu procenu, a d < 0 ranu. Za istih 10 dana greške kasna procena donosi kaznu 1,72, a rana 1,16.
- Odnos kazni ne bira model, nego onaj ko zna cene grešaka, kao kod [[Funkcija cilja|funkcije cilja]].
- Simetrična metrika, na primer prosečna apsolutna greška u danima, može da proglasi boljim model koji češće kasni.
