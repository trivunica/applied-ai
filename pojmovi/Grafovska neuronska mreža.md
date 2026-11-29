
---
tip: pojam  
aliases: [Graph neural network, GNN]    
izvor: "Zhou, J. i dr. (2020). Graph neural networks: A review of methods and applications. AI Open, 1, 57–81. https://doi.org/10.1016/j.aiopen.2021.01.001"
---

# Grafovska neuronska mreža (Graph neural network)

## Definicija

Grafovska neuronska mreža je model mašinskog učenja zasnovan na neuronskim mrežama koji u okviru [[AI tehnologija|AI tehnologije]] obrađuje podatke predstavljene grafom, koristeći strukturu grafa i dostupna svojstva njegovih čvorova i grana.

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] koristi grafovsku neuronsku mrežu uz vremensko modelovanje za prognoziranje aktivnosti gripa. Model obrađuje [[Prostorno-vremenski graf|prostorno-vremenski graf]] zasnovan na [[Mreža mobilnosti|mreži mobilnosti]] i istorijskim epidemiološkim podacima. Pri predikciji broja slučajeva u području B može koristiti podatke o tom području i područjima sa kojima je povezano.

## Napomene

- Grafovska neuronska mreža je model mašinskog učenja, dok je graf struktura podataka.
- Može se koristiti za [[Predikcija|predikciju]] svojstava čvorova, grana ili celokupnog grafa.
- Uz odgovarajuće vremensko modelovanje može formirati [[Prostorno-vremenska prognoza|prostorno-vremenske prognoze]].
- Neuronski model koji nezavisno obrađuje vremenske serije pojedinačnih područja, bez korišćenja strukture grafa, nije grafovska neuronska mreža.
- Doprinos grafovske strukture kvalitetu predikcija potrebno je utvrditi [[Evaluacija|evaluacijom]]. Povezanost koju model koristi nije nužno uzročno-posledična.