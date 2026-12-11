---
tip: pojam
aliases: [Continuous control]
izvor: "Lillicrap, T. P. i dr. (2016). Continuous control with deep reinforcement learning. ICLR 2016. arXiv:1509.02971"
---
# Kontinualno upravljanje (continuous control)

## Definicija
Kontinualno upravljanje je [[Karakteristika|karakteristika]] [[AI tehnologija|AI tehnologije]] vrste [[Odlučivanje|odlučivanje]] u kojoj [[Politika|politika]] akciju bira kao vrednost iz neprekidnog opsega (na primer brzinu ili ugao skretanja), a bira je u veoma kratkim razmacima.

## Primer
Politika upravljanja AGV vozilom u fabrici [[Orion Precizni Delovi]] svakih 100 ms bira brzinu vozila između 0 i 1,2 m/s i ugao skretanja između -30 i 30 stepeni. Za razliku od sistema za raspoređivanje transporta, koji posle završenog zadatka bira jedan od nekoliko zahteva, ova politika u jednoj vožnji do mašine izabere više stotina akcija.

## Napomene
- Zbog učestalosti odlučivanja čovek ne može da odobrava svaku akciju. [[Ljudski nadzor|Ljudski nadzor]] se ovde svodi na mogućnost zaustavljanja i na ograničenja koja važe nezavisno od politike, jer čovek ne može da odbaci ili odobri svaku akciju koja se bira na 100 ms (vidi [[Bezbednosni filter akcija]]).
- Kontinualno upravljanje je jedna od karakteristika po kojima se robotske primene učenja potkrepljivanjem razlikuju od odlučivanja o redosledu zadataka: odluke su česte i neposredno određuju fizičko kretanje vozila.
- Algoritmi učenja prilagođeni diskretnim akcijama (na primer Deep Q-Network) ne mogu direktno da se primene na ovakve zadatke, a pretvaranje neprekidnog opsega u konačan skup akcija gubi strukturu opsega i brzo uvećava broj akcija.
- Česte odluke znače veliki broj koraka po vožnji, pa je za učenje potrebno mnogo iskustva ([[Efikasnost uzoraka|efikasnost uzoraka]]).
