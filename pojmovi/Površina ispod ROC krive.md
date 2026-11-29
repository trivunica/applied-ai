---
tip: pojam
aliases: [Area under the ROC curve, AUC, AUROC]
izvor: "Hanley, J. A., McNeil, B. J. (1982). The meaning and use of the area under a receiver operating characteristic (ROC) curve. Radiology, 143(1), 29-36."
---

# Površina ispod ROC krive (Area under the ROC curve)

## Definicija

Površina ispod ROC krive je [[Metrika uspeha|metrika uspeha]] koja meri koliko model razlikuje primere u kojima je pojava prisutna od primera u kojima nije, nezavisno od izabranog [[Prag odlučivanja|praga odlučivanja]]. Jednaka je verovatnoći da model nasumično izabranom primeru sa pojavom dodeli viši skor nego nasumično izabranom primeru bez nje.

## Primer

Model u Poliklinici Lipa svakom snimku grudnog koša dodeljuje skor od 0 do 1. Ako se nasumično izaberu jedan snimak sa čvorom i jedan bez čvora, površina 0,90 znači da će snimak sa čvorom u 90% takvih parova dobiti viši skor.

## Napomene

Vrednost 1,0 znači savršeno razlikovanje, a 0,5 pogađanje. Ne zavisi od praga, pa ne govori o [[Radna tačka|radnoj tački]], niti o [[Pozitivna prediktivna vrednost|pozitivnoj prediktivnoj vrednosti]], koja zavisi od [[Prevalencija|prevalencije]]. ROC kriva prikazuje [[Osetljivost|osetljivost]] i [[Specifičnost|specifičnost]] za sve pragove. Pad površine na podacima iz druge ustanove vidi u [[Spoljašnja validacija|spoljašnjoj validaciji]].
