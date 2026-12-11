---
tip: pojam
aliases: [Sample efficiency]
izvor: "Zhao, W., Queralta, J. P., Westerlund, T. (2020). Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey. arXiv:2009.13303, uvod (pojam sample inefficiency)"
---
# Efikasnost uzoraka (sample efficiency)

## Definicija
Efikasnost uzoraka je [[Karakteristika|karakteristika]] [[AI tehnologija|AI tehnologije]] koja uči interakcijom sa [[Okolina|okolinom]]: broj interakcija (uzoraka) koji joj je potreban da postigne zadati kvalitet rada. Što je potrebno manje interakcija, efikasnost je veća.

## Primer
Politika upravljanja AGV vozilom u fabrici [[Orion Precizni Delovi]] treba oko 10 miliona koraka upravljanja da nauči da stigne do mašine bez sudara. Pri 10 koraka u sekundi to je oko 12 dana neprekidne vožnje stvarnog vozila, uz habanje i zauzetu halu. U simulatoru se isti broj koraka odradi mnogo brže.

## Napomene
- Niska efikasnost uzoraka je [[Nedostatak|nedostatak]] u robotici, jer svaka stvarna interakcija traje, troši opremu i nosi rizik.
- Zato se uči u simulatoru ([[Učenje u simulaciji|učenje u simulaciji]]), što uvodi [[Jaz između simulacije i stvarnosti|jaz između simulacije i stvarnosti]].
