
---
tip: pojam  
aliases: [Data leakage]     
izvor: "Kaufman, S., Rosset, S., Perlich, C. i Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance. ACM Transactions on Knowledge Discovery from Data, 6(4), Article 15. https://doi.org/10.1145/2382577.2382579"
---

# Curenje podataka (Data leakage)

## Definicija

Curenje podataka je [[Problem|problem]] pri kojem informacije koje modelu ne bi bile dostupne u predviđenim uslovima primene ili koje su namenjene nezavisnoj evaluaciji neprimereno utiču na razvoj ili evaluaciju modela, što može dovesti do neopravdano optimistične procene uspešnosti [[AI tehnologija|AI tehnologije]].

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] sprovodi [[Retrospektivno testiranje|retrospektivno testiranje]] modela. Na kraju pete nedelje za područje A dostupno je 95 prijavljenih slučajeva gripa dijagnostikovanih tokom te nedelje, dok konačna vrednost od 180 postaje dostupna tek na kraju sedme nedelje. Ako se 180 koristi kao ulaz pri simuliranju prognoze formirane na kraju pete nedelje, model dobija tada nedostupne informacije.

## Napomene

- Curenje podataka u mašinskom učenju razlikuje se od neovlašćenog otkrivanja poverljivih podataka u informacionoj bezbednosti i ne podrazumeva napadača kao kod [[Trovanje podataka|trovanja podataka]].
- Može nastati tokom pripreme podataka, treniranja, odabira modela i [[Evaluacija|evaluacije]], na primer kada se parametri pretprocesiranja određuju i na osnovu testnog skupa.
- Može nastati pri formiranju [[Prostorno-vremenski graf|prostorno-vremenskog grafa]] korišćenjem tada nedostupnih informacija iz budućnosti.
- [[Kašnjenje u prijavljivanju]] zahteva proveru stvarne vremenske dostupnosti istorijskih podataka.
- Korišćenje naknadno poznatih ishoda isključivo za proveru uspešnosti prethodno formiranih predikcija nije curenje podataka.
- Može se sprečavati razdvajanjem podataka za treniranje, validaciju i testiranje, kontrolom pretprocesiranja i vremenske dostupnosti podataka.