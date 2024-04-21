
## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-jjelcic22/blob/master/Documentation/glavniuse3.png)
1.Dijagram slučajeva korištenja

U dijagramu slučaja korištenja nalaze se svi prioritetni zahtjevi. Između "Prijave" i "Registracije" imamo vezu `<<include>>` jer da bi se korisnik mogao prijaviti mora biti registriran. Također između "Očitavanje karte" i "Kupnja karte" jer da bi se karta očitala mora se prvo kupiti, "Definiranje voznog reda" i "Definiranje stanica" kako bi se mogao red definirati moramo imati prethodno definirane stanice.


### 2.2. Specifikacija slučaja korištenja - Unos  podataka u vozni red

#### 2.2.1. Detaljna specifikacija - Unos podataka u vozni red
Naziv|Opis
------|--------- 
Naziv| Unos podataka u vozni red
Kratki opis| Korisnik će moći unositi podatke u formu voznog reda .
Sudionici| Korisnik i Sustav
Okidači| Korisnik pristupa formi za unos  podataka u vozni red
Preduvjet| Korisnik je zaposlenik poduzeća Gradski autobusi Varaždin.
Stanje sustava nakon uspješnog izvršenja| Podaci su pohranjeni i vidljivi u aplikaciji.
Iznimke| Unos podataka koji se preklapaju s drugim vozovima.
Stanje sustava nakon pojave iznimke| Sustav šalje poruku o grešci i podaci nisu pohranjeni
Standardni proces| (1) Korisnik se prijavljuje u sustav <br/> (2) Sustav verificira prijavu <br/> (3) Sustav šalje formu za unos u vozni red <br/> (4) Korisnik unosi podatke u formu voznog reda <br/> (5)Sustav ažurira bazu podatak<br/> (6) Podaci su pohranjeni i vidljivi u sustavu<br/> (7) Sustav šalje poruku o uspješnosti unosa<br/> (8) Sustav konstantno ažurira podatke u bazi <br/>
Alternativni procesi|   (6') Podaci nisu pohranjeni<br/> (7')Sustav šalje poruku o neuspješnosti unosa <br/>


#### 2.2.2. Skice ekrana uključenih - Unos podataka u vozni red
![Skica ekrana](https://github.com/foivz/pi2024-zadace-jjelcic22/blob/master/Documentation/Screenshot%202024-03-24%20164637.png)

#### 2.2.3. Dijagram slijeda - Unos podataka u vozni red
![Dijagram slijeda](https://github.com/foivz/pi2024-zadace-jjelcic22/blob/master/Documentation/Screenshot%202024-04-21%20191441.png)
3. Dijagram slijeda

U  slučaju korištenja FormaUnosa predstavlja sučelje između sustava i korisnika, te joj je dodijeljen stereotip granice. Sustav možemo promatrati kao kontrolni element , jer upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja, pa mu dodjeljujemo stereotip kontrole . Baza dobiva stereotip entiteta  jer ćemo u ovom spremištu podataka unositi nove podatke o voznom redu.
Interakcija započinje tako što Korisnik u FormaUnosa unosi nove podatke o voznom redu, Sustav preuzima unesene podatke i provjerava  ispravnost samih podataka. Ako je unos neispravan, FormaUnosa će prikazati poruku o neispravnosti , u suprotnom će Sustav stvoriti nove podatke o prijevozu na osnovu preuzetih podataka i pohraniti u spremište podataka Baza.

#### 2.2.4. Dijagram aktivnosti - Unos podataka u vozni red
![Dijagram aktivnosti](https://github.com/foivz/pi2024-zadace-jjelcic22/blob/master/Documentation/dijakt.png)
4. Dijagram aktivnosti

U konkretan slučaj korištenja uključena su dva sudionika: vlasnik i Campify (sustav). Okidač slučaja korištenja je vlasnik pa početni čvor stavljamo u njegovu domenu odgovornosti. Vlasnik otvara formu za unos podataka i unosi odgovarajuće podatke o smještajnim jedinicama. Sustav preuzima unesene podatke i provjerava ih. Aktivnost _Provjeriti ispravnosti unesenih podataka_ odvija se tako da se dohvaća i ispituje svaki pojedinačni uneseni podatak, ako samo jedan podatak nije ispravan, sustav će označiti cijeli unos kao neispravan i aktivnost završava. Ako su dohvaćeni svi podaci i svaki uneseni podatak je bio ispravan sustav će unos označiti kao ispravan te aktivnost završava. Završetkom aktivnosti imamo grananje gdje se ispituje ispravnost unosa. Ako je unos neispravan sustav će prikazati poruku vlasniku o neispravnosti unesenih podataka inače će stvoriti nove smještajne jedinice, unijeti ih i prikazati poruku vlasniku o uspješnosti unosa.


#### 2.2.5. Dijagram klasa - Unos podataka u vozni red
![Dijagram klasa](https://github.com/foivz/pi2024-zadace-jjelcic22/blob/master/Documentation/klase3.png)
5. Dijagram klasa

U  slučaj korištenja imamo četri klase. Između klase Korisnik i Forma_unosa imamo osnovnu agregaciju jer klasa Korisnik koristi klasu Format_unosa. Između klase Korisnik i Vozni red imamo neusmjerenu asocijaciju jer klasa  korisnik zna za klasu Vozni_red. Klasa Dokument je generalizacija klasa Forma_unosa i Vozni red.
Kod klasa Forma_unosa i Vozni red imamo kompoziciju jer klasa Vozni_red uvijek nastaje prema Formi_unosa.

### 2.3. Specifikacija slučaja korištenja - Kreiranje izvještaja
#### 2.3.1. Detaljna specifikacija - Kreiranje izvještaja
| Naziv                                    | Opis                                                                    |
|------------------------------------------|-------------------------------------------------------------------------|
| Kreiranje izvještaja                    | Korisnicima će biti omogućeno kreiranje izvještaja koji je ispunjen    |
|                                          | statističkim podacima.                                                  |
| Sudionici                                | Korisnik i Sustav                                                       |
| Okidači                                  |                                                                         |
| Preduvjet                                | Korisnik je zaposlenik poduzeća Gradski autobusi Varaždin               |
| Stanje sustava nakon uspješnog izvršenja | Sustav izdaje izvještaj s podacima koje je korisnik tražio             |
| Iznimke                                  | Baza podataka je prazna                                                 |
| Stanje sustava nakon pojave iznimke      | Sustav je prazan te ne može prikazati nikakve podatke                  |
| Standardni proces                       | (1) Prijava korisnika u sustav<br/> (2) Sustav verificira prijavu<br/> (3) Korisnik daje zahtjev za izradu izvještaja <br/> (4) Sustav šalje formu za kreiranje izvještaja <br/> (5) Korisnik odabire željene podatke <br/> (6) Sustav šalje podatke korisniku podatke u obliku izvještaja<br/> |
| Alternativni procesi                    | (6') Sustav šalje poruku kako ne posjeduje tražene podatke             |


#### 2.3.2. Skice ekrana uključenih - Kreiranje izvještaja
![Skica ekrana](https://github.com/foivz/pi2024-zadace-jjelcic22/blob/master/Documentation/Screenshot%202024-03-24%20165936.png)
6. Skica ekrana

#### 2.3.3. Dijagram slijeda - Kreiranje izvještaja
![Dijagram slijeda](https://github.com/foivz/pi22-zadace-kprevisic20/blob/090ffd26fd6a48e46bdf7f0e11f0ca1d81d4136b/Documentation/SD2-Pretrazivanje.png)
7. Dijagram slijeda

U konkretan slučaj korištenja FormaPretraživanja predstavlja sučelje između sustava i nastavnika, te joj dodjeljujemo stereotip granice. Pretraživač možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja, pa mu dodjeljujemo stereotip kontrole. SmještajnaJedinica dobiva stereotip entiteta jer ćemo iz ovog spremišta podataka dohvaćati smještajne jedinice. 
Interakcija započinje tako što Vlasnik u FormaPretraživanja unosi nove podatke za pretraživanje slobodnih smještajnih jedinica. FormaPretraživanja šalje zahtjev da se pretraže slobodne jedinice, Pretraživač iz spremišta podataka SmještajnaJedinica dohvaća sve smještajne jedinice i provjerava ih jesu li dostupne. Ako slobodne smještajne jedinice postoje FormaPretraživanja će prikazati iste inače će prikazati poruku o nedostupnosti smještajnih jedinica.

#### 2.3.4. Dijagram aktivnosti - Kreiranje izvještaja
![Dijagram aktivnosti korištenja](https://github.com/foivz/pi22-zadace-kprevisic20/blob/5cfbe27af165d76968e42e461d828a8070b93dca/Documentation/AD2-Pretrazivanje.jpg)
8. Dijagram aktivnosti

U konkretan slučaj korištenja uključena su dva sudionika: vlasnik i Campify (sustav). Okidač slučaja korištenja je vlasnik pa početni čvor stavljamo u njegovu domenu odgovornosti. Vlasnik otvara formu za pretraživanje slobodnih smještajnih jedinica. Sustav dohvaća sve smještajne jedinice i nakon toga slijedi aktivnost _Provjeriti dostupnost smještajne jedinice_. Aktivnost započinje dohvaćanjem smještajne jedinice. Sustav provjerava postoji li sljedeća smještajna jedinica čiju dostupnost treba provjeriti te ako ne postoji sljedeća smještajna jedinica, aktivnost se završava. Ako postoji, provjerava se je li dohvaćena smještajna jedinica dostupna. Smještajna jedinica koja je dostupna sustav će označiti kao slobodnu, te se dohvaća sljedeća smještajna jedinica. Ako smještajna jedinica nije dostupna, sustav će samo dohvatiti sljedeću ako postoji. Nakon izlaska iz aktivnosti, sustav prikazuje sve slobodne smještajne jedinice, a vlasnik ih pregledava.

#### 2.3.5. Dijagram klasa - Kreiranje izvještaja
![Dijagram klasa](https://github.com/foivz/pi22-zadace-kprevisic20/blob/1c3d06ebdabaa494934467a8c3c5774010e76f4a/Documentation/CD2-Pretrazivanje.png)
9. Dijagram klasa

U konkretan slučaj korištenja imamo pet klasa. Između klase Osoba i Vlasnik imamo generalizaciju jer klasa Osoba poopćenje (generalizacija) onoga što se u stvarnosti pojavljuje u više oblika. Između klase Vlasnik i FormaPretrazivanja, SmjestajnaJedinica imamo usmjerene asocijacije jer klasa Vlasnik zna za klasu FormaPretrazivanja, SmjestajnaJedinica i može pristupiti njenim vidljivim atributima i operacijama, dok obrnuto ne vrijedi. Klasa FormaPretrazivanja metodom btnPretrazi dohvaća objekt klase Pretrazivac, pa između ovih dviju klasa crtamo vezu osnovne agregacije. Također osnovnu agregaciju imamo između klase Pretrazivac i klase SmjestajnaJedinica jer metodom DohvatiSJ klasa Pretrazivac dohvaća sve objekte klase SmjestajnaJedinica.

### 2.4. Kompletan dijagram klasa
![Kompletan dijagram klasa](https://github.com/foivz/pi22-zadace-kprevisic20/blob/c54d115fdc711638aeb7e129f96429dd0da6cdbd/Documentation/CD0-Kompletan.png)
10. Kompletan dijagram klasa

U kompletnom dijagramu klasa imamo sedam klasa. Između klase Osoba i Vlasnik imamo generalizaciju jer klasa Osoba poopćenje (generalizacija) onoga što se u stvarnosti pojavljuje u više oblika. Između klase Vlasnik i FormaUnosa, FormaPretrazivanja, SmjestajnaJedinica imamo usmjerene asocijacije jer klasa Vlasnik zna za klasu FormaUnosa, FormaPretrazivanja, SmjestajnaJedinica i može pristupiti njenim vidljivim atributima i operacijama, dok obrnuto ne vrijedi. Klasa FormaUnosa metodom btnUnesi dohvaća objekt klase Unositelj, pa između ovih dviju klasa crtamo vezu osnovne agregacije, isti slučaj je kod klase FormaPretrazivanja i Pretrazivac. Također osnovnu agregaciju imamo između klase Pretrazivac i klase SmjestajnaJedinica jer metodom DohvatiSJ klasa Pretrazivac dohvaća sve objekte klase SmjestajnaJedinica. Instanca klase SmještajnaJedinica uvijek nastaje unutar već postojeće instance klase Unositelj pa ćemo tu vezu prikazati kao kompoziciju. 

### 2.5. Kompletan model podataka (ERA dijagram)
![Kompletan model podataka](https://github.com/foivz/pi22-zadace-kprevisic20/blob/884643ede46ec0d4d9d1befc677bb739c6abc2d4/Documentation/ERD-Kompletan.png)
9. Kompletan model podataka

U kompletnom modelu podatka (ERA dijagram) imamo pet entiteta, četiri jaka i jedan slabi entitet. Vezu između entiteta Vlasnici i Forme unosa je jedan naprema više veza jer vlasnik može imati vise formi unosa (može više puta unijeti podatke) dok forma unosa može imati samo jednog vlasnika (samo jedan vlasnik može unijeti podatke u trenutku). Isto vrijedi za vezu između entiteta Vlasnici i Forme Pretraživanja. Između entiteta Forme Unosa i Smještajne Jedinice je veza jedan naprema više jer jedna forma unosa može imati više smještajnih jedinica (u jednom unosu možemo imati više smještajnih jedinica) dok smještajna jedinica može imati samo jednu formu unosa (smještajnu jedinicu je stvorila samo jedna forma unosa). Veza između entiteta Smještajne Jedinice i Forme Pretraživanja je više naprema više jer forma pretraživanja mogu sadržavati više smještajnih jedinica dok ista smještajna jedinica se mogu pojaviti u više formi pretraživanja.