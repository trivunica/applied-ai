---
tip: pojam
aliases: [Ground truth, Reference standard, Gold standard]
izvor: "STARD 2015 (Bossuyt i sar., BMJ), termin reference standard. TREBA PROVERITI formulaciju"
---
# Referentna istina (Ground truth)

## Definicija
Referentna istina je skup oznaka ili vrednosti koje se u [[Evaluacija|evaluaciji]] uzimaju kao tačan odgovor, prema kojem se ocenjuje izlaz AI tehnologije.

## Primer
Za snimke iz Poliklinike Lipe referentna istina je konsenzus dvojice radiologa, a za sumnjive čvorove nalaz biopsije. Sistem se ocenjuje po tome koliko se njegov izlaz poklapa sa tim oznakama.

## Napomene
Referentna istina je operativna osnova poređenja, a ne nužno nepogrešivo znanje. Ako je pogrešna, pogrešna je i ocena sistema: sistem koji pronađe čvor koji su radiolozi propustili biće ocenjen kao da je pogrešio. Neoznačen primer ne treba smatrati negativnim bez potvrde da je zaista pregledan, a ni pregled nije potvrda. Za sumnjive čvorove referentna istina je biopsija, a za snimke koje radiolozi nisu označili samo je njihovo očitavanje. Ako radiolozi propuste čvor i sistem ga propusti, slučaj se računa kao tačno negativan, pa [[Odziv|odziv]] sistema izgleda bolji nego što jeste. Zato je referentna istina za negativne slučajeve slabija nego za pozitivne.
