
---
tip: pojam  
aliases: [Re-identification, Reidentification]  
izvor: "NIST SP 800-188 (2023). De-Identifying Government Datasets: Techniques and Governance. https://doi.org/10.6028/NIST.SP.800-188"
---

# Ponovna identifikacija (Re-identification)

## Definicija

Ponovna identifikacija je postupak ponovnog povezivanja podataka iz kojih su uklonjene ili izmenjene informacije koje omogućavaju identifikaciju sa identitetom pojedinca na kojeg se podaci odnose, što u slučaju neovlašćene identifikacije može predstavljati [[Problem|problem]] pri obradi podataka za potrebe [[AI tehnologija|AI tehnologije]].

## Primer

Regionalna epidemiološka služba sa kojom sarađuje [[Poliklinika Lipa]] razmatra individualne lokacijske zapise kao mogući izvor podataka za formiranje [[Mreža mobilnosti|mreže mobilnosti]]. Tokom ovlašćene provere privatnosti na sintetičkim zapisima, čiji su neposredni identifikatori zamenjeni oznakama, utvrđen je identitet jedne izmišljene osobe. To predstavlja ponovnu identifikaciju u kontrolisanom primeru. Za sistem prognoziranja koriste se agregirani podaci.

## Napomene

- Uklanjanje ili zamena neposrednih identifikatora ne garantuje anonimnost.
- Ponovna identifikacija može nastati nezavisno od AI tehnologije ili biti deo ovlašćene provere zaštite privatnosti. Neovlašćena ponovna identifikacija može narušiti privatnost i poverljivost.
- Ponovna identifikacija nije isto što i [[Rizik|rizik]] ponovne identifikacije, koji obuhvata verovatnoću događaja i veličinu njegovih posledica.
- Analiza agregiranih podataka bez utvrđivanja identiteta pojedinaca sama po sebi nije ponovna identifikacija.
- Minimizacija podataka, kontrola pristupa i odgovarajući nivo agregiranja mogu predstavljati [[Rešenje|rešenja]] za ublažavanje rizika. Agregiranje ne garantuje anonimnost.
- Uticaj mere zaštite na korisnost podataka i kvalitet izlaza AI tehnologije treba [[Evaluacija|evaluacijom]].