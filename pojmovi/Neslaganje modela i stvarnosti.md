---
tip: pojam
aliases: [model discrepancy, model inadequacy, neslaganje modela]
izvor: "Kennedy, M. C., O'Hagan, A. (2001). Bayesian calibration of computer models. Journal of the Royal Statistical Society: Series B, 63(3), 425–464. https://doi.org/10.1111/1467-9868.00294"
---
# Neslaganje modela i stvarnosti (model discrepancy)

## Definicija
Neslaganje modela i stvarnosti je [[Problem|problem]] u kome se izlaz [[Model zasnovan na fizici|modela zasnovanog na fizici]] sistematski razlikuje od izmerenog ponašanja [[Fizički entitet|fizičkog entiteta]] i kada su parametri modela podešeni tako da najbolje prate merenja.

## Primer
Model zasnovan na fizici za vreteno mašine CNC-07 u fabrici [[Orion Precizni Delovi]] iz brzine obrtaja i opterećenja računa temperaturu kućišta vretena. Na 12.000 obrtaja u minuti model daje 52 °C, a senzor meri 58 °C. Posle podešavanja parametara prema tri meseca očitavanja razlika pada na oko 4 °C, ali ne nestaje i raste sa brzinom obrtaja, jer jednačine modela ne obuhvataju zagrevanje podmazivanja u ležaju.

## Napomene
- Neslaganje nije šum merenja. Šum je nasumičan, a neslaganje je sistematsko: model greši na isti način u istim uslovima.
- [[Jaz između simulacije i stvarnosti]] je posledica neslaganja kada je model simulator u kome se uči [[Politika|politika]]: simulatoru unutrašnjeg transporta nedostajalo je zakrčenje prolaza, pa je politika u hali bila lošija. Ovde neslaganje pogađa izlaz modela, a tamo naučenu politiku. Razlikuje se i od [[Promena raspodele podataka|promene raspodele podataka]], u kojoj se menjaju podaci, a ne model.
- Podešavanje parametara modela prema merenjima se u literaturi zove *calibration*, ali nije isto što i [[Kalibracija modela|kalibracija modela]] u ovoj bazi, koja se odnosi na usklađenost iskazanih verovatnoća sa učestalošću ishoda.
- Rešenje je [[Hibridni model|hibridni model]], u kome model mašinskog učenja uči upravo ovu razliku.
- Model zasnovan na fizici nije AI tehnologija, ali neslaganje postaje problem AI tehnologije kada ona uči iz tog modela: [[Zamenski model|zamenski model]] ga nasleđuje, a otkazi simulirani fizičkim modelom u [[Prenosno učenje|prenosnom učenju]] ga prenose u model preostalog veka.
