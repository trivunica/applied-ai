---
tip: pojam
aliases: [surrogate model, surogat model]
izvor: "Willard, J., Jia, X., Xu, S., Steinbach, M., Kumar, V. (2023). Integrating Scientific Knowledge with Machine Learning for Engineering and Environmental Systems. ACM Computing Surveys, 55(4), odeljci 2.2 i 2.5. https://doi.org/10.1145/3514228"
---
# Zamenski model (surrogate model)

## Definicija
Zamenski model je [[AI tehnologija]] vrste [[Analiza sadržaja|analiza sadržaja]]: model mašinskog učenja naučen na parovima ulaza i izlaza spore simulacije, koji za nove ulaze daje [[Predikcija|predikciju]] izlaza te simulacije znatno brže od nje.

## Primer
Planer proizvodnje u fabrici [[Orion Precizni Delovi]] želi da pre sastanka proveri dvadeset scenarija rada vretena mašine CNC-07 do planiranog servisa. Detaljna simulacija vretena za jedan scenario traje 40 minuta. Inženjer za AI sisteme je simulaciju preko noći pokrenuo 2.000 puta za brzine od 6.000 do 12.000 obrtaja u minuti i različita opterećenja, i na tim rezultatima naučio zamenski model. On za jedan scenario daje procenu temperature i opterećenja ležaja za oko 20 milisekundi.

## Napomene
- Zamenski model uči iz simulacije, ne iz stvarnosti, pa ne može biti tačniji od simulacije koju oponaša. Ako simulacija ima [[Neslaganje modela i stvarnosti|neslaganje sa stvarnošću]], zamenski model ga nasleđuje.
- Pouzdan je samo u opsegu ulaza za koje je simulacija pokretana. Upit za 14.000 obrtaja u primeru je [[Ekstrapolacija|ekstrapolacija]].
- Brzina je ono što [[Digitalni blizanac|digitalnom blizancu]] omogućava da odgovori na pitanje „šta ako“ dok čovek čeka odgovor.
- Razlika od [[Hibridni model|hibridnog modela]]: zamenski model zamenjuje spor model bržim, a hibridni ispravlja fizički model podacima iz stvarnog rada.
