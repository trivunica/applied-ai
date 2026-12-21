---
tip: pojam
aliases: [extrapolation, out-of-distribution generalization, rad van opsega učenja]
izvor: "Willard, J., Jia, X., Xu, S., Steinbach, M., Kumar, V. (2023). Integrating Scientific Knowledge with Machine Learning for Engineering and Environmental Systems. ACM Computing Surveys, 55(4), uvod i odeljak 2.1. https://doi.org/10.1145/3514228"
---
# Ekstrapolacija (extrapolation)

## Definicija
Ekstrapolacija je [[Nedostatak|nedostatak]] [[AI tehnologija|AI tehnologije]] naučene iz podataka: za ulaze van opsega uslova na kojima je model učio izlaz nije pouzdan, a izgleda isto kao izlaz za ulaze unutar tog opsega.

## Primer
[[Zamenski model]] vretena mašine CNC-07 u fabrici [[Orion Precizni Delovi]] naučen je na simulacijama za brzine od 6.000 do 12.000 obrtaja u minuti. Planer proizvodnje pita kakva će biti temperatura ležaja na 14.000 obrtaja. Model za 20 milisekundi vraća broj, bez ikakvog znaka da je pitanje van onoga što je video. Puna simulacija za isti scenario daje temperaturu višu za 9 °C.

## Napomene
- Model ne prijavljuje sam da je ulaz van opsega. Zato se opseg ulaza na kojima je model učio čuva uz model, a za ulaze van njega sistem vraća upozorenje ili se prelazi na [[Rezervni postupak|rezervni postupak]], u primeru na punu simulaciju.
- [[Model zasnovan na fizici]] je manje osetljiv na ekstrapolaciju, jer fizički zakoni važe i van izmerenih uslova. To je jedan od razloga za [[Hibridni model|hibridni model]].
- Reč ekstrapolacija u užem smislu označava predikciju van opsega poznatih podataka. U ovoj bazi pojam označava nedostatak koji se tada javlja, slično kao kod [[Kalibracija modela|kalibracije modela]], gde je značenje u bazi uže od značenja u literaturi.
- Opseg nije samo raspon svakog ulaza posebno. Brzina od 11.000 obrtaja i najveće opterećenje mogu biti svaki u opsegu, a da model nikad nije video njihovu kombinaciju.
- Isti nedostatak ograničava [[Randomizacija domena|randomizaciju domena]]: politika naučena na nasumično menjanim uslovima simulatora nije pouzdana kada stvarni uslov leži van zadatog opsega.
- Ekstrapolacija je jedan od razloga zašto [[Promena raspodele podataka|promena raspodele podataka]] dovodi do grešaka: posle promene, model radi na ulazima kakve nije video.
