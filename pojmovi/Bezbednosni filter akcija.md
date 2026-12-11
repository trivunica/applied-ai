---
tip: pojam
aliases: [Safety filter, Shield, Action shield]
izvor: "Alshiekh, M. i dr. (2018). Safe Reinforcement Learning via Shielding. AAAI 2018, 32(1). https://doi.org/10.1609/aaai.v32i1.11797"
---
# Bezbednosni filter akcija (safety filter, shield)

## Definicija
Bezbednosni filter akcija je vrsta [[Zaštitna ograda|zaštitne ograde]] za AI tehnologiju koja bira akcije: proverava svaku akciju koju je [[Politika|politika]] izabrala pre izvršenja i zamenjuje je bezbednom akcijom samo ako bi izabrana akcija narušila bezbednosno [[Ograničenje|ograničenje]].

## Primer
Politika upravljanja AGV vozilom u fabrici [[Orion Precizni Delovi]] predlaže brzinu od 0,8 m/s. Filter iz senzora rastojanja vidi osobu na 1,2 m u zoni u kojoj rade ljudi i umesto predložene akcije izvršava zaustavljanje. Kada nema osobe u blizini, akciju propušta nepromenjenu.

## Napomene
- Pravilo filtera je napisano ručno i može se proveriti bez naučene politike, pa važi i kada je politika nepredvidiva. Kao i [[Zaštitna ograda|zaštitna ograda]], radi automatski i pokriva samo ono što pravilo propisuje.
- Razlika od opšte zaštitne ograde: filter radi u svakom koraku upravljanja, u realnom vremenu, nad akcijom vozila, a ne nad tekstom. Sigurnosni skener AGV vozila iz konteksta Orion je poslednja linija iza filtera: zaustavlja vozilo nezavisno od politike i filtera.
- Filter je zabrana opasnih akcija koju sprovodi sistem, a ne politika, što je jedno od rešenja za [[Nebezbedno istraživanje|nebezbedno istraživanje]]. Sistem za raspoređivanje transporta greši zastojem, pa mu filter ne treba, dok greška politike kretanja može da povredi osobu.
- Ne zamenjuje [[Ljudski nadzor|ljudski nadzor]] ni zahteve koje za bezvozačka industrijska vozila propisuje ISO 3691-4:2023.
