# Specifikacija softverskih zahtjeva za sustav upravljanja gradskim prijevozom putnika


## 1. Uvod

### 1.1. Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva koje zahtijevaju Gradski autobusi Varaždin za željeni sustav koji će biti korišten u svrhu svakodnevnog autobusnog prijevoza. Dokument je namijenjen vodećem odboru Gradskih autobusa Varaždin kao moguće rješenje za njihov zahtjev o novom sustavu koji im je potreban.
### 1.2. Opseg
Softversko rješenje nosi naziv MAVZ (Moderni Autobusi Varaždin) , te će navedeno rješenje služiti kako bi se lakše odvijala kupnja(od strane korisnika) , prodaja(od strane izdavatelja) , te kako bi korisniku bio olakšan način provjere vremena i cijena vozova . Najveće olakšanje koje će se osjetiti uz pomoć MAVZ-a jest velika ušteda vremena od strane korisnika i izdavatelja , korisnici neće morati čekati u redovima kako bi kupili karte te će imati pristup rasporedu svih prijevoza na vlastitom mobilnom uređaju(mobilna aplikacija) ili osobnom računalu(web aplikacija) , također se rješava problem loše vidljivosti autobusnih linija i voznog reda  i praćenje autobusnih prijevoza što uključuje okvirno vrijeme dolaska i odlaska sa stanice te vrijeme dolaska na željeno odredište .
### 1.3. Definicije, akronimi i skraćenice
* MAVZ – Moderni Autobusi Varaždin – softversko rješenje
* Korisnik – svaki pojedinac koji će koristiti ovo rješenje za kupnju autobusnih karata te provjere voznog reda , te također pojedinci koji se bave održavanjem sustava kao što su na primjer zaposlenici Gradskih autobusa Varaždin
* Izdavatelj – Gradski autobusi Varaždin
* ZET -  Zagrebački električni tramvaj

### 1.4. Reference
* Predložak temeljen na IEEE 830-1998 dokumentu
* Dokument „Korisnički zahtjevi za sustav upravljanja gradskim prijevozom putnika“
* Dokument Analiza i specifikacija zahtjeva - Smjernice za pisanje zahtjeva

### 1.5. Struktura dokumenta


## 2. Općeniti opis

### 2.1. Perspektiva proizvoda
MAVZ će biti relativno neovisno rješenje , imat će mnoge sličnosti sustava koji se koristi od strane ZET-a , no znatno manje kompleksan , s obzirom da je autobusni promet u Varaždinu manji nego tramvajski promet u Zagrebu. Zaduženi pojedinci poduzeća Gradskih autobusa Varaždin će biti zaduženi za postavljanje redovitih vozova u aplikaciju ,  te također za  priopćavanje svih neočekivanih ili iznenadnih promjena koje se tiču promjene voznog reda putem same aplikacije koja je unutar sustava . Softversko rješenje će koristiti bazu podataka iz kojih će se povlačiti stalni ( svakodnevni) vozovi , no nestandardni će se morati analogno unositi.
Neki od protokola koji će biti korišteni putem MAVZ-a su  3D Secure protokol (kod online plaćanja ) , te će također postojati korisnička služba koja će se baviti problemima novih korisnika koji još nisu naučili koristiti aplikaciju. Korisnička služba će se sastojati od zaposlenika koji će proći temeljitu obuku za tu ulogu. 
### 2.2. Funkcije proizvoda

### 2.3. Karakteristike korisnika
Glavne funkcije proizvoda bi bile :
* Pregled voznog reda – korisnici će biti u mogućnosti preko MAVZ aplikacije vidjeti vozni red čak tjednima ( u budućnosti i mjesecima ) unaprijed 
* Online kupnja karata – biti će omogućena beskontaktna kupnja karata putem aplikacije , što će znatno olakšati posao i korisniku i izdavaču
* Praćenje stanja putnika u autobusu preko prijave u aplikaciji – putnici će preko aplikacije sustavu dati informaciju o tome jesu li ušli u autobus i kada su izaći
* Praćenje lokacije vozila – prikaz trenutne lokacije svakog pojedinog vozila Gradskih autobusa Varaždin
* Definiranje autobusnih stanica i voznog reda – uspostavljanje preciznih i jasnih lokacija na kojima bi putnici ulazili i izlazili iz autobusa te rasporeda budućih prijevoza
* Recenzije usluga – korisnici će imati mogućnost ostavljanja recenzije nakon svake vožnje
* Samostalno očitavanje karte na ulazu – korisnici će samostalno morati očitati karte na ulazu u autobus
* Registracija i prijava u sustav – korisnik će biti obavezan izvršiti registraciju kako bi pristupio sustavu ili prijavu , ako je već registriran .

### 2.4. Ograničenja

### 2.5. Pretpostavke i ovisnosti

### 2.6. Ostalo


## 3. Funkcionalni zahtjevi

Identifikator | Jedinstveni identifikator zahtjeva.
-- | --
Zahtjev | Opis zahtjeva u obliku „Sustav će   omogućiti <funkcionalnost> <objekt> uz <ograničenja>“.   Stil pisanja treba biti ujednačen. Prilikom formulacije vodite se prihvaćenim   smjernicama za definiranje zahtjeva, kao npr. onima navedenim u INCOSE   Smjernicama za pisanje zahtjeva.
Obrazloženje | Obrazloženje zašto zahtjev   postoji/zašto je potreban.
Način   provjere | Kriterij provjere ili testni scenarij   koji će omogućiti utvrđivanje je li zahtjev ispunjen ili nije.
Prioritet   [1-5] | Prioritet zahtjeva (1 – najveći   prioritet, 5 najmanji prioritet)
Izvor/Porijeklo | Naziv dokumenta kojim je zahtjev   propisan ili dionika koji je podnio zahtjev.

### 3.1. Dinamika realizacije zahtjeva


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

### 4.2. Upotrebljivost softvera

### 4.3. Performanse softvera

### 4.4. Izvođenje softvera i okruženje

### 4.5. Sigurnost i privatnost

### 4.6. Ostalo

## 5. Skice zaslona


