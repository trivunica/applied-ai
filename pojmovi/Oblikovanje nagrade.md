---
tip: pojam
aliases: [Reward shaping]
izvor: "Ng, A. Y., Harada, D., Russell, S. J. (1999). Policy Invariance Under Reward Transformations: Theory and Application to Reward Shaping. ICML 1999"
---
# Oblikovanje nagrade (reward shaping)

## Definicija
Oblikovanje nagrade je vrsta [[Rešenje|rešenja]] za nisku [[Efikasnost uzoraka|efikasnost uzoraka]] kada se [[Nagrada|nagrada]] dobija retko: [[Politika|politici]] se dodaje pomoćna nagrada koja joj daje signal i pre ostvarenja cilja.

## Primer
Politika upravljanja AGV vozilom u fabrici [[Orion Precizni Delovi]] dobija nagradu tek kada vozilo stigne do CNC-07. Na početku učenja gotovo nikada ne stigne, pa nema signala iz kog bi učila. Zato dobija i malu pomoćnu nagradu za svako smanjenje rastojanja do mašine.

## Napomene
- Ng, Harada i Russell su pokazali da pomoćna nagrada oblika razlike potencijala dva uzastopna stanja (uz faktor umanjenja) ne menja optimalnu politiku. Druge vrste pomoćnih nagrada mogu da je promene.
- Ako se nagrada za približavanje dodeljuje pri svakom približavanju, a ne kao razlika potencijala, vozilo može da vozi napred i nazad i skuplja nagradu. To je [[Hakovanje nagrade|hakovanje nagrade]]: Rešenje je uvelo nov [[Problem|problem]].
