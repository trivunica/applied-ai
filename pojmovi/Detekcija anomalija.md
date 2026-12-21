---
tip: pojam
aliases: [anomaly detection, otkrivanje anomalija]
izvor: "Chandola, V., Banerjee, A., Kumar, V. (2009). Anomaly Detection: A Survey. ACM Computing Surveys, 41(3), čl. 15. https://doi.org/10.1145/1541880.1541882"
---
# Detekcija anomalija (anomaly detection)

## Definicija
Detekcija anomalija je vrsta [[Detekcija|detekcije]] kojom se utvrđuje da podaci odstupaju od očekivanog ponašanja, i kada klasa odstupanja nije unapred zadata.

## Primer
[[Digitalni blizanac]] vretena mašine CNC-07 u fabrici [[Orion Precizni Delovi]] za trenutnu brzinu i opterećenje daje očekivanu amplitudu vibracija. Razlika između izmerene i očekivane amplitude zove se rezidual. Kada je rezidual tri dana zaredom iznad zadate granice, sistem šalje upozorenje rukovodiocu održavanja. Amplituda od 4 mm/s je normalna na 12.000 obrtaja u minuti, a na 6.000 daje rezidual iznad granice, što fiksni prag na samoj amplitudi ne bi razlikovao.

## Napomene
- Granica reziduala je [[Prag odlučivanja|prag odlučivanja]]: niža granica smanjuje broj propuštenih kvarova, ali povećava broj [[Lažno pozitivna detekcija|lažnih upozorenja]].
- Kada se režim rada promeni, a model nije ažuriran, rezidual raste i bez kvara. To je [[Promena raspodele podataka|promena raspodele podataka]] i vodi u [[Zamor od upozorenja|zamor od upozorenja]].
- Upozorenje kaže da se mašina ne ponaša kako je očekivano, a ne zašto. Uzrok utvrđuje rukovodilac održavanja ili sistem za dijagnostiku kvarova.
