---
tip: pojam
aliases: [data assimilation, procena stanja, state estimation]
izvor: "Carrassi, A., Bocquet, M., Bertino, L., Evensen, G. (2018). Data assimilation in the geosciences: An overview of methods, issues, and perspectives. WIREs Climate Change, 9(5), e535. https://doi.org/10.1002/wcc.535 TREBA PROVERITI formulaciju"
---
# Asimilacija podataka (data assimilation)

## Definicija
Asimilacija podataka je [[Analiza sadržaja|analiza sadržaja]] čiji je izlaz [[Procena trenutnog stanja|procena trenutnog stanja]] sistema, dobijena spajanjem predikcije modela o tome kako se sistem menja i merenja koja pristižu, tako da veću težinu ima izvor sa manjom [[Neizvesnost|neizvesnošću]].

## Primer
Istrošenost ležaja vretena mašine CNC-07 u fabrici [[Orion Precizni Delovi]] ne meri nijedan senzor. Model u [[Digitalni blizanac|digitalnom blizancu]] vretena procenjuje da je posle 3.000 sati rada istrošenost oko 60%. Model mašinskog učenja iz porasta amplitude vibracija procenjuje oko 70%, ali su očitavanja vibracija zašumljena, pa je ta procena nesigurnija. Blizanac spaja dve procene u 63%, bliže proceni manje nesigurnog izvora, i uz nju navodi raspon nesigurnosti. Postupak se ponavlja sa svakim novim očitavanjem.

## Napomene
- Razlika od [[Sinhronizacija u realnom vremenu|sinhronizacije u realnom vremenu]]: sinhronizacija prenosi u model stanje koje senzor direktno meri (traka je stala), a asimilacija procenjuje stanje koje se ne meri.
- [[Procena trenutnog stanja]] se može dobiti i bez modela promene sistema, na primer iz obrasca kašnjenja prijava. Asimilacija koristi i model i merenja.
- Najpoznatiji postupak asimilacije je Kalmanov filter. Način na koji spaja procene je crna kutija.
- Sam postupak spajanja nije mašinsko učenje. AI tehnologija u asimilaciju ulazi kao jedan od izvora: model koji iz vibracija procenjuje istrošenost, ili [[Hibridni model|hibridni]] i [[Zamenski model|zamenski model]] kao model promene sistema.
- Ako model ne zna za promenu na mašini, na primer za zamenu vretena, asimilacija nastavlja od pogrešnog stanja. Zato je potrebna [[Kontinuirana validacija|kontinuirana validacija]].
