---
tip: pojam
aliases: [Safe reinforcement learning, Safe RL]
izvor: "García, J., Fernández, F. (2015). A Comprehensive Survey on Safe Reinforcement Learning. Journal of Machine Learning Research, 16(42), 1437-1480"
---
# Bezbedno učenje potkrepljivanjem (safe reinforcement learning)

## Definicija
Bezbedno učenje potkrepljivanjem je vrsta [[Rešenje|rešenja]] za [[Nebezbedno istraživanje|nebezbedno istraživanje]] u kome se [[Politika|politika]] uči tako da maksimizuje očekivani [[Povrat|povrat]] uz poštovanje bezbednosnih [[Ograničenje|ograničenja]] tokom učenja, tokom primene ili u oba perioda.

## Primer
Politika upravljanja AGV vozilom u fabrici [[Orion Precizni Delovi]] uči da skrati vreme vožnje do mašine, ali se kršenja bezbednosnih ograničenja (brzina u zoni ljudi, rastojanje od osobe) računaju kao posebna cena koja ne sme da pređe zadatu granicu. Brža vožnja koja krši ograničenja ne računa se kao bolje rešenje.

## Napomene
- García i Fernández razlikuju dva pristupa: izmena kriterijuma optimalnosti uvođenjem faktora bezbednosti i izmena procesa istraživanja uz spoljno znanje ili meru rizika.
- Ograničenja važe u modelu na kome se uči, pa ne garantuju bezbednost u hali ([[Jaz između simulacije i stvarnosti|jaz između simulacije i stvarnosti]]). Uspeh se meri [[Stopa kršenja ograničenja|stopom kršenja ograničenja]].
- Granica se primenjuje na očekivanu kumulativnu cenu kroz celu epizodu (vožnju), ne na svaki pojedinačni korak — to je razlika u odnosu na [[Bezbednosni filter akcija|bezbednosni filter akcija]], koji zabranjuje opasnu akciju u svakom koraku. Ako nijedan korak tokom učenja ne zadovoljava ograničenje, politika se i dalje trenira: optimizacija samo dodatno kažnjava kršenja, bez garancije da će ograničenje biti ispunjeno.
