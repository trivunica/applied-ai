---
tip: pojam
aliases: [Domain randomization]
izvor: "Tobin, J. i dr. (2017). Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World. IEEE/RSJ IROS 2017. arXiv:1703.06907"
---
# Randomizacija domena (domain randomization)

## Definicija
Randomizacija domena je vrsta [[Prenos iz simulacije u stvarnost|prenosa iz simulacije u stvarnost]] u kojoj se tokom [[Učenje u simulaciji|učenja u simulaciji]] nasumično menjaju parametri simulatora (na primer trenje poda, masa tereta, šum senzora, osvetljenje), tako da [[Politika|politika]] nauči da radi u celom opsegu uslova.

## Primer
U svakom treningu simulator hale fabrike [[Orion Precizni Delovi]] nasumično bira trenje poda, od suvog do mokrog od rashladne tečnosti, masu palete od 200 do 800 kg i šum senzora rastojanja. Politika upravljanja AGV vozilom zato uči da koči oprezno u svim varijantama, pa mokro mesto kod CNC-07 više nije nepoznat uslov.

## Napomene
- Polazna pretpostavka je da će, ako je varijabilnost u simulatoru dovoljno velika, stvarnost za politiku biti samo još jedna varijanta.
- Randomizacija ne pomaže ako stvarni uslov leži izvan zadatog opsega, na primer ako je pod klizaviji nego što je najmanje trenje u simulatoru. Preširok opseg obično daje preopreznu i sporu vožnju, pa se opseg bira prema stvarnim merenjima.
