
---
tip: pojam  
aliases: [Spatiotemporal graph, Spatio-temporal graph]  
izvor: "Jin, G. i dr. (2024). Spatio-Temporal Graph Neural Networks for Predictive Learning in Urban Computing: A Survey. IEEE Transactions on Knowledge and Data Engineering, 36(10), 5388–5408. https://doi.org/10.1109/TKDE.2023.3333824"
---

# Prostorno-vremenski graf (Spatiotemporal graph)

## Definicija

Prostorno-vremenski graf je graf koji predstavlja prostorne odnose između entiteta i promene svojstava čvorova ili grana ili strukture grafa tokom vremena i može se koristiti kao [[Ulaz|ulaz]] [[AI tehnologija|AI tehnologije]].

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] predstavlja geografska područja A, B i C čvorovima grafa, a njihovu povezanost granama [[Mreža mobilnosti|mreže mobilnosti]]. Svakom čvoru pridružuje vremensku seriju nedeljnog broja prijavljenih slučajeva gripa u tom području.

## Napomene

- Struktura grafa može biti nepromenljiva ili se menjati tokom vremena.
- Prostorni odnosi mogu se predstaviti fizičkim vezama, geografskim udaljenostima, intenzitetom interakcija ili statističkom sličnošću entiteta.
- Grane prostorno-vremenskog grafa ne moraju predstavljati kretanje ljudi.
-Graf predstavlja podatke, a ne model. Može biti ulaz [[Grafovska neuronska mreža|grafovske neuronske mreže]] u sistemu za formiranje [[Prostorno-vremenska prognoza|prostorno-vremenskih prognoza]].
- Graf koji predstavlja samo prostorne odnose, bez vremenske dimenzije, nije prostorno-vremenski graf.
- Postojanje grane ne predstavlja samo po sebi dokaz uzročno-posledičnog odnosa.