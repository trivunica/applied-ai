---
tip: pojam
aliases: [Sim-to-real transfer, Sim2Real]
izvor: "Zhao, W., Queralta, J. P., Westerlund, T. (2020). Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey. arXiv:2009.13303"
---
# Prenos iz simulacije u stvarnost (sim-to-real transfer)

## Definicija
Prenos iz simulacije u stvarnost je vrsta [[Rešenje|rešenja]] za [[Jaz između simulacije i stvarnosti|jaz između simulacije i stvarnosti]]: postupak kojim se [[Politika|politika]] naučena u simulatoru ([[Učenje u simulaciji|učenje u simulaciji]]) primenjuje u stvarnoj [[Okolina|okolini]], uz mere koje smanjuju razliku u njenom ponašanju.

## Primer
Politika upravljanja AGV vozilom u fabrici [[Orion Precizni Delovi]] nauči vožnju u simulatoru hale. Pre nego što preveze prvu paletu, vozilo vozi praznu halu malom brzinom uz nadzor operatera, a tek zatim, kada ne krši bezbednosna ograničenja, prevozi palete.

## Napomene
- Postoji više metoda: [[Randomizacija domena|randomizacija domena]], prilagođavanje domena, imitaciono učenje, dopuna simulatora podacima iz stvarnog rada i fino podešavanje na stvarnom vozilu.
- Fino podešavanje na stvarnom vozilu vraća [[Nebezbedno istraživanje|nebezbedno istraživanje]]: Rešenje tako može da uvede nov [[Problem|problem]].
