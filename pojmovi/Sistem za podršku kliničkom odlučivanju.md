---
tip: pojam
aliases: [clinical decision support system, CDSS, sistem za podršku kliničkom odlučivanju]
izvor: "Sutton i sar., An overview of clinical decision support systems: benefits, risks, and strategies for success, npj Digital Medicine 3, 17 (2020), https://doi.org/10.1038/s41746-020-0221-y"
---
# Sistem za podršku kliničkom odlučivanju (clinical decision support system, CDSS)

## Definicija
Sistem za podršku kliničkom odlučivanju je [[Odlučivanje|AI tehnologija odlučivanja]] koja, u trenutku lekarovog rada sa konkretnim pacijentom, na osnovu podataka tog pacijenta bira kliničku akciju (dijagnostički postupak, terapiju, upućivanje) i lekaru je daje kao preporuku. [[Odluka]] sistema se izvršava tek kada je lekar prihvati, a lekar može da je odbaci i izabere drugu akciju.

## Primer
U [[Poliklinika Lipa|Poliklinici Lipa]] sistem za podršku kliničkom odlučivanju je ugrađen u elektronski karton pacijenta. Kada lekar opšte prakse propiše klaritromicin pacijentu koji već uzima simvastatin, sistem upozorava na opasnu interakciju lekova i predlaže drugi antibiotik. Kada radiolog na sistematskom pregledu potvrdi sumnjiv plućni čvor na rendgenskom snimku grudnog koša, isti sistem iz nalaza i podataka pacijenta (godine, pušenje) procenjuje verovatnoću da je čvor maligni i predlaže upućivanje na CT u bolnicu ili kontrolni snimak za tri meseca. Lekar vidi preporuke i odlučuje.

## Napomene
- Postoje dve vrste. **Sistemi zasnovani na znanju** primenjuju pravila koja su zapisali stručnjaci (interakcije lekova, alergije, doze). **Sistemi zasnovani na podacima** koriste model naučen iz podataka (procena rizika). Obe vrste su AI tehnologija u smislu baze.
- **Preporuka** je odluka sistema koja čeka lekarovo prihvatanje. CDSS je zato odlučivanje sa [[Čovek u petlji|čovekom u petlji]]: sistem bira akciju, a lekar je odobrava. Ako je lekar odbaci i izabere drugu akciju, izvršena odluka je lekarova. Svi problemi u ovom poglavlju nastaju na tom koraku odobravanja.
- **Upozorenje** je vrsta preporuke koja se odnosi na akciju koju je lekar već započeo ili na stanje pacijenta koje traži pažnju. Ono preporučuje da lekar tu akciju ili stanje preispita, na primer da promeni propisani lek. Svako upozorenje je preporuka, ali nije svaka preporuka upozorenje.
