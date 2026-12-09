---
tip: pojam
aliases: [Mobility network]
izvor: "Venkatramanan, S. i dr. (2021). Forecasting influenza activity using machine-learned mobility map. Nature Communications, 12, 726. https://doi.org/10.1038/s41467-021-21018-5"
---

# Mreža mobilnosti (Mobility network)

## Definicija

Mreža mobilnosti je graf čiji čvorovi predstavljaju lokacije ili geografska područja, a grane tokove kretanja ljudi između njih, koji se može koristiti kao [[Ulaz|ulaz]] [[AI tehnologija|AI tehnologije]].

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] koristi agregirane podatke o kretanju stanovništva između područja A, B i C. Čvorovi predstavljaju područja, a usmerene grane tokove kretanja između njih. Težina grane od A do B predstavlja broj putovanja iz A u B tokom jedne nedelje.

## Napomene

- Grane mogu biti usmerene i imati težine koje predstavljaju intenzitet kretanja. Struktura mreže i težine grana mogu se menjati tokom vremena.
- Mreža mobilnosti može se kombinovati sa vremenskim serijama radi formiranja [[Prostorno-vremenski graf|prostorno-vremenskog grafa]].
- Nereprezentativni podaci o mobilnosti mogu doprineti [[Pristrasnost|pristrasnosti]] modela.
- Graf koji predstavlja samo geografsko susedstvo, bez podataka o kretanju ljudi, nije mreža mobilnosti.
- Mreža mobilnosti ne predstavlja nužno neposredne kontakte između pojedinaca niti dokaz prenosa infekcije.
- Individualni lokacijski zapisi, kada bi se koristili za njeno formiranje, nose rizik [[Ponovna identifikacija|ponovne identifikacije]].
