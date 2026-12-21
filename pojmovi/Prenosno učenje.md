---
tip: pojam
aliases: [transfer learning, prenos znanja]
izvor: "Pan, S. J., Yang, Q. (2010). A Survey on Transfer Learning. IEEE Transactions on Knowledge and Data Engineering, 22(10), 1345–1359. https://doi.org/10.1109/TKDE.2009.191 TREBA PROVERITI formulaciju"
---
# Prenosno učenje (transfer learning)

## Definicija
Prenosno učenje je [[Rešenje|rešenje]] za slučaj kada o ciljnom sistemu ima premalo podataka u kome se model prvo nauči na podacima srodnog izvornog sistema, a zatim prilagodi ciljnom sistemu na manjem skupu njegovih podataka.

## Primer
U evidenciji rada vretena mašine CNC-07 u fabrici [[Orion Precizni Delovi]] samo 20 od 1.000 intervala prethodi otkazu ([[Neuravnoteženost klasa|neuravnoteženost klasa]]). CNC-09 je iste serije, sa vretenom istog tipa. Model za procenu [[Preostali korisni vek|preostalog korisnog veka]] prvo se uči na očitavanjima i otkazima CNC-09 i na otkazima simuliranim [[Model zasnovan na fizici|modelom zasnovanim na fizici]], a zatim se prilagođava na podacima CNC-07. Pre upotrebe prolazi [[Evaluacija|evaluaciju]] na podacima CNC-07 koje nije video.

## Napomene
- Rešenje može da stvori nov [[Problem|problem]]: ako se izvorni i ciljni sistem razlikuju, na primer ako CNC-09 radi drugačije naloge na drugim brzinama, preneseno znanje može da pogorša model (negativni prenos). To je [[Promena raspodele podataka|promena raspodele podataka]] između izvora i cilja.
- [[Prenos iz simulacije u stvarnost]] je poseban slučaj prenosnog učenja u kome je izvor simulator, a model koji se prenosi [[Politika|politika]].
- Prenos ne mora biti između mašina. Izvor mogu biti i simulirani otkazi, ali oni nose [[Neslaganje modela i stvarnosti|neslaganje modela i stvarnosti]] fizičkog modela koji ih je napravio.
- Uz 20 otkaza u evidenciji, u podacima za evaluaciju ostaje samo nekoliko otkaza, pa je i sama ocena modela nesigurna.
- Kako se model prilagođava iznutra je crna kutija.
