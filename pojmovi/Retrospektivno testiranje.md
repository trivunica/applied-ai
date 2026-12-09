
---
tip: pojam  
aliases: [Backtesting]  
izvor: "Hewamalage, H., Ackermann, K. i Bergmeir, C. (2023). Forecast evaluation for data scientists: common pitfalls and best practices. Data Mining and Knowledge Discovery, 37, 788–832. https://doi.org/10.1007/s10618-022-00894-5"
---

# Retrospektivno testiranje (Backtesting)

## Definicija

Retrospektivno testiranje je [[Evaluacija|evaluacija]] u kojoj se na osnovu istorijskih podataka simulira formiranje [[Predikcija|predikcija]] u prethodnim vremenskim trenucima, korišćenjem tada dostupnih informacija, a dobijene predikcije porede se sa naknadno poznatim ishodima.

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] evaluira model za formiranje [[Prostorno-vremenska prognoza|prostorno-vremenskih prognoza]]. Za odabrane nedelje prethodne sezone simulira formiranje prognoza broja prijavljenih slučajeva gripa po područjima za narednu nedelju. Pri treniranju i formiranju prognoza koriste se samo informacije dostupne u odgovarajućem trenutku. Prognoze se porede sa naknadno kompletiranim epidemiološkim podacima.

## Napomene

- Može se sprovoditi postupnim pomeranjem trenutka formiranja predikcije kroz istorijske podatke (rolling-origin evaluation). Način treniranja i ažuriranja treba da odgovara predviđenim uslovima primene.
- Može se koristiti za evaluaciju tačkastih i [[Probabilistička prognoza|probabilističkih prognoza]], kao i [[Procena trenutnog stanja|procena trenutnog stanja]].
- Uspešnost se izražava odgovarajućim [[Metrika uspeha|metrikama uspeha]]. Rezultati se mogu porediti sa referentnim modelom (baseline model) pod istim uslovima.
- Kada postoji [[Kašnjenje u prijavljivanju|kašnjenje u prijavljivanju]], potrebno je razlikovati tada dostupne podatke od naknadno kompletiranih podataka.
- Treninaranje na celokupnoj sezoni i predstavljanje rezultata na istim podacima kao uspešnosti na neviđenim podacima nije ispravno retrospektivno testiranje. [[Curenje podataka]] može dovesti do neopravdano dobrih rezultata.
- Dobri istorijski rezultati ne garantuju uspešnost u budućnosti, naročito u slučaju [[Promena raspodele podataka|promene raspodele podataka]].