---
tip: pojam
aliases: [Constraint violation rate]
izvor: "García, J., Fernández, F. (2015). A Comprehensive Survey on Safe Reinforcement Learning. Journal of Machine Learning Research, 16(42), 1437-1480"
---
# Stopa kršenja ograničenja (constraint violation rate)

## Definicija
Stopa kršenja ograničenja je vrsta [[Metrika uspeha|metrike uspeha]]: broj slučajeva u kojima je sistem prekršio bezbednosno [[Ograničenje|ograničenje]], podeljen merom izloženosti, na primer pređenim putem ili časovima rada.

## Primer
Tokom probne vožnje od 20.000 m u hali fabrike [[Orion Precizni Delovi]] AGV je tri puta prešao dozvoljenu brzinu od 0,5 m/s u zoni u kojoj rade ljudi. Stopa je 0,15 kršenja na 1.000 m. U simulatoru je ista politika imala 0 kršenja na 1.000 m.

## Napomene
- Bez delioca bi duža probna vožnja izgledala gore, pa se broj kršenja deli izloženošću.
- Nula u simulatoru ne dokazuje nulu u hali ([[Jaz između simulacije i stvarnosti|jaz između simulacije i stvarnosti]]).
- Sama stopa nije dovoljna: vozilo koje stoji ima nula kršenja. Uz nju se meri vreme vožnje do mašine.
