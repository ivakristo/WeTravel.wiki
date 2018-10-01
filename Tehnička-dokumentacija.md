# Tehnička dokumentacija
***
## WeTravel aplikacija
***
Tim 18014
* Ivana Krišto, 41967/13-I
* Matteo Pečnjak, <<index>>
* Ivan Slavko Matić, 44007/15-R
***
## 1.**Uvod**
Projekt smo započeli u sklopu kolegija Programsko inženjerstvo na Fakultetu organizacije i informatike. Ovaj dokument predstavlja tehničku dokumentaciju aplikacije WeTravel. Tehnička dokumentacija se sastoji od sljedećih dijelova:
* Specifikacija zahtjeva
* Dijagram slučajeva korištenja (Use Case Diagram)
* Dijagram aktivnosti (Activity Diagram)
* Dijagram klasa (Class Diagram)
* ERA model (Entity-Relationship Model)

### 1.1. Svrha
Svrha tehničke dokumentacije je detaljan opis rada aplikacije WeTrevel. U ovom dokumentu biti će objašnjena svrha i glavne značajke same aplikacije, njeni softverski zahtjevi i problemi koje je potrebno definirati i riješiti kako bi se poslovni proces mogao odvijati bez grešaka. 

### 1.2. Namjena
WeTravel aplikacijom ostvarujemo suvremenu digitalizaciju sustava za putovanje. Aplikacija će omogućiti zaposlenicima odnosno korisnicima sustava da imaju detaljnu evidenciju i organizacijski sustav za dizajn idealnog putovanja putnika.

### 1.3. Opseg
Aplikacija WeTravel namijenjena je za upravljanje turističkim agencijama. Cilj je zaposlenicima turističkih agencije što je više moguće olakšati evidenciju putnika, rezervacija i njihovih putovanja.
Da bi se pristupilo funkcionalnostima aplikacije potrebno se prvo prijaviti s valjanim korisničkim imenom i lozinkom koju je administrator dodijelio zaposlenicima. Nakon prijave prikazuju se mogućnosti definiranja novih destinacija, putovanja, dodatnih aktivnosti, putnika te pregled istih. Uz to aplikacija još nudi mogućnost izdavanja računa, pregleda statistike i pritiskom na tipku F1 prikazuje se mogućnost "Pomoć".

### 1.4. Definicije, akronimi i kratice
**Administrator**: Tip zaposlenika koji ima sve funkcionalnosti aplikacije WeTravel. 

**Zaposlenik**: Tip zaposlenika koji ima korisnički račun dodijeljen od strane administratora i zadužen je za dodavanje novih putnika, prijavu istih na željeno putovanja i izdavanje računa za njihovu rezervaciju.

**Vodič**: Tip zaposlenika koji također ima korisnički račun dodijeljen od strane administratora i njegova uloga je definiranje detalja vezanih uz dodatne aktivnosti putovanja za koje je zadužen.

###  1.5. Reference
Ovaj dokument je izrađen je prema IEEE Std 830-1998 predlošku za Software Requirements Specifications.

###  1.6. Korišteni alati
* Microsoft Visual Studio 2017
* MS SQL Server 2017
* Microsoft Project
* Microsoft Office
* GitHub
* C# (.NET Framework)
* Visual Paradigm CE 15.0

## 2. **Sveobuhvatni opis aplikacije**
U ovom poglavlju biti će opisana aplikacija i njeni zahtjevi.

### 2.1. Perspektiva aplikacije

### 2.2. Funkcionalnosti aplikacije
1. Prijava, registracija i odjava korisnika - Ivana Krišto
2. Izdavanje računa, pregleda i izvještaja - Ivana Krišto
3. Stvaranje putovanja od strane administratora i pregled svih putovanja - Matteo Pečnjak
4. Administracija putnika i putovanja - Matteo Pečnjak
5. Postavljanje, dodjela vodiča na putovanje - Ivan Slavko Matić
6. Stvaranje plana obliaženja vezanog uz destinacije putovanja - Ivan Slavko Matić

### 2.3. Korisnički zahtjevi
Tri su tipa korisnika aplikacije WeTravel:
1. Administrator 
2. Zaposlenik 
3. Vodič

Svi korisnici imaju korisnički račun koji je kreiran od strane administratora. 
Administrator upravlja zaposlenicima, destinacijama i putovanjima. Može kreirati, ažurirati korisničke račune i po potrebi mijenjati status korisničkih računa zaposlenika, destinacije i putovanja. 
Zaposlenik upravlja putnicima na putovanju - prijavljuje ih na putovanja, ažurira njihove podatke i po potrebi ih odjavljuje s putovanja. Nakon prijavljivanja putnika na putovanje zaposlenik izdaje račun putniku.
Vodič nakon prijave na destinaciju koju je kreirao administrator definira same detalje za dodatne aktivnosti vezane za odabranu destinaciju.

### 2.4. Nefunkcionalni zahtjevi
**Pomoć**

Ukoliko korisnici aplikacije imaju bilo kakvih nejasnoća vezanih uz korištenje aplikacije nudi im se pomoć pritiskom na tipku F1. U bilo kojem dijelu aplikacije pritiskom na tipku F1 otvara se novi prozor sa odgovarajućim uputama za rad s aplikacijom.

**Korisničko sučelje**

Za razvoj korisničkog sučelja korišteno je razvojno okruženje Microsoft Visual Studio Enterprise 2017 verzija 15.4.4. Dizajn korisničkog sučelja je prilagođen korisnicima aplikacije WeTravel.
## 3. **Opis dizajna sustava**
### 3.1. Arhitektura WeTravel

![Arhitektura WeTravel](https://s18.postimg.cc/3qzk4sgd5/Screenshot_20.png)

<p align="center"><i>Slika 1. Arhitektura WeTravel</i></p>

### 3.2. Slučajevi korištenja

Temeljem korisničkih zahtjeva određeno je 10 slučajeva korištenja:
1. Prijava
2. Administracija korisnika
3. Administracija destinacija
4. Administracije putovanja
5. Pregled putovanja
6. Administracija putnika na putovanju
7. Izdavanje računa putniku
8. Pregled statistike
9. Prijava vodiča na putovanje
10. Određivanje detalja vezanih uz dodatne aktivnosti 



[![Use_Case_We_Travel.png](https://s33.postimg.cc/yvm7qgtvj/Use_Case_We_Travel.png)](https://postimg.cc/image/789icd8or/)

<p align="center"><i>Slika 2. Dijagram slučajeva korištenja za aplikaciju WeTravel</i></p>

Slučaj korištenja "Prijava" je predvjet za korištenja svih ostalih funkcionalnosti aplikacije. Svi korisnici se prijavljuje sa korisničkim imenom i lozinkom te nakon toga ovisno o tipu korisnika prikazuje se odgovarajući glavni izbornik.

**Administrator**

Nakon prijave u sustav administratoru se prikazuje glavni izbornik koji nudi tri mogućnosti: administracija korisnika, administracija destinacija i administracija putovanja.
Slučaj korištenja "Administracija korisnika" omogućava administratoru da kreira nove korisničke račune za zaposlenike i vodiče, ažurira ih i po potrebi ih briše.
Slučaj korištenja "Administracija destinacija" administratoru omogućava kreiranje novih, ažuriranje i brisanje postojećih destinacija.
Slučaj korištenja "Administracija putovanja" omogućava administratoru kreiranje novih, ažuriranje i brisanje postojećih putovanja.

**Zaposlenik**

Nakon prijave u sustav zaposleniku se prikazuje glavni izbornik koji nudi dvije mogućnosti: pregled putovanja i pregled statistike.
Slučaj korištenja "Pregled putovanja" zaposleniku prikazuje sva kreirana aktivna putovanja od strane administratora. Klikom na jedno od ponuđenih putovanja korisnik ima mogućnost prijave putnika na putovanje.
Slučaj korištenja "Administracija putnika na putovanju" zaposleniku omogućava prijavu putnika na putovanje, ažuriranje njegovih podataka i po potrebi odjavljivanje putnika sa putovanja. 
Slučaj korištenja "Izdavanje računa putniku" zaposlenku omogućava izadavnje računa nakon što obavi prijavu putnika na putovanje.
Slučaj korištenja "Pregled statisike" zaposleniku omogućava pregled statisike za sve destinacije i putovanja.
 
**Vodič**

Nakon prijave u sustav vodiču se prikazuje glavni izbornik koji nudi mogućnosti prijave vodiča na putovanje.
Slučaj korištenja "Prijava vodiča na putovanje" vodiču omogućava da se prijavi na jedno od aktivnih putovanja koje je kreirao administrator. 
Slučaj korištenja "Određivanje detalja vezanih uz dodatne aktivnosti" omogućava vodiču nakon što se prijavio na putovanje da definira neke osnovne informacije o dodatnim aktivnostima tog putovanja. 

### 3.3. Prijava

![Dijagram aktivnosti za slučaj korištenja Prijava](https://s18.postimg.cc/hzz6mmxe1/Prijava_Dijagram_Aktivnosti.jpg)

<p align="center"><i>Slika 3. Dijagram aktivnosti za slučaj korištenja Prijava</i></p>

Slučaj korištenja "Prijava" započinje nakon što korisnik aktivira aplikaciju. Zatim slijedi inicijalizacija forme i prikaz forme za prijavu. Korisnik unosi korisničko ime i lozinku te se u bazi provjerava ispravnost unesenih podataka. Ako korisničko ime ili lozinka nisu ispravni korisnik opet unosi podatke. Kada korisnik ispravno unese podatke za prijavu prikazuje se odgovarajući glavni izbornik ovisno o tipu korisnika. Odjavom korisnika iz sustava zatvara se forma.

### 3.3.1. Scenarij prijave

Prijava u aplikaciju:
* Korisnik otvara aplikaciju
* Sustav prikazuje formu za unos korisničkog imena i lozinke
* Korisnik unosi korisničko ime i lozinku
* Sustav prikazuje poruku o uspješnoj prijavi

Iznimke:

* Korisnik odustaje od prijave: forma se zatvara.
* Korisnik unosi neispravno korisničko ime ili lozinku: sustav prikazuje poruku o neuspješnoj prijavi u rad te dopušta ponovni unos podataka.
* Povezivanje na bazu nije uspjelo: sustav prikazuje poruku o neuspješnom spajanju na bazu podataka

### 3.4. Administracija korisničkih računa
[![Administacija_Korisnickih_Racuna_Dijagram_Aktivnosti.jpg](https://s33.postimg.cc/urzhmdvtb/Administacija_Korisnickih_Racuna_Dijagram_Aktivnosti.jpg)](https://postimg.cc/image/nc080l83v/)
<p align="center"><i>Slika 4. Dijagram aktivnosti za slučaj korištenja Administracija korisničkih računa</i></p>

Slučaj korištenja Administracija korisničkih računa započinje inicijalizacijom forme, zatim dohvaćanjem podataka iz baza i popunjavanjem forme te prikazom. Klikom na gumb "Novi korisnički račun" otvara se forma za dodavanje novog korisničkog računa u kojoj je potrebno unijeti sve podatke o zaposleniku. Pritiskom na gumb "Spremi" uneseni podaci se šalju bazi, podaci se spremaju i forma se zatvara. Administrator odabire zaposlenika (korisnički račun) i ima dvije mogućnosti: promjenu statusa korisničkog računa i ažuriranje postojećeg korisničkog računa. Klikom na gumb "Promjena statusa korisničkog računa" administrator mijenja status odabrani korisnički račun, podaci u bazi se ažuriraju i odabrani korisnički račun postaje aktiva/blokiran. Klikom na gumb "Uredi korisnički račun" otvara se nova forma koja je popunjena podacima odabranog korisničkog računa. Nakon obavljenih izmjena administrator klikom na gumb "Uredi" šalje izmijenjene podatke bazi, podaci se spremaju i forma se zatvara.

### 3.4.1. Scenarij administracije korisničkih računa
* Korisnik odabire mogućnost administracije korisničkih računa
* Sustav prikazuje formu za administriranje korisničkih računa
* Sustav dohvaća podatke o zaposlenicima iz baze podataka
* Korisnik odabire kreiranje novog korisničkog računa
* Otvara se forma za dodavanje novog korisničkog računa
* Korisnik ispunjava formu podacima
* Korisnik odabire postojeći korisnički računi 
* Pritiskom na gumb "Uredi korisnički račun" otvara se forma za uređivanje zaposlenika
* Korisnik ispunjava formu podacima
* Korisnik odabire postojeći korisnički računi 
* Pritiskom na gumb "Promijeni status korisničkog računa" odabrani korisnički račun se aktivira/blokira
* Podaci u bazi se ažuriraju



### 3.5. Pregled statistike

![Dijagram aktivnosti za slučaj korištenja Pregled statistike](https://s22.postimg.cc/ecjw05o81/Screenshot_30.png)

<p align="center"><i>Slika 5. Dijagram aktivnosti za slučaj korištenja Pregled statistike</i></p>

Slučaj započinje inicijalizacijom forme zatim dohvaćanjem podataka iz baze te popunjavanjem i prikazom forme. Korisnik odabire putovanje nakon čega aplikacija prikazuje statistiku po odabranom putovanju. Statistika je u obliku standardnog  grafa. Odjavom korisnika iz sustava zatvara se forma.

### 3.5.1. Scenarij pregleda statistike
* Zaposlenik otvara formu statistike.
* Sustav popunjava formu podacima dohvaćenim iz baze podataka.
* Zaposlenik odabire putovanje za koje želi prikazati statistiku.
* Sustav prikazuje poruku o uspješnom ispisu

Iznimke: 

* Povezivanje na bazu nije moguće: sustav priakzuje poruku o nemogućnosti povezivanja

### 3.6. Administracija putovanja

[![Screenshot_30.png](https://s22.postimg.cc/ibh3irn35/Screenshot_30.png)](https://postimg.cc/image/xwyf2pz19/)

<p align="center"><i>Slika 6.  Dijagram aktivnosti za slučaj korištenja Administracija putovanja</i></p>
<p align="justify">Administrator otvara formu s prikazom svih putovanja u bazi podataka, da bi se
podaci prikazali u formi potrebno je iz baze povuci sve zapise putovanja. 
Nakon toga dolazi odabir izmedu dodavanja novog putovanja u bazu ili ažuriranje 
postojeceg putovanja. Odabirom dodavanja novog zapisa administrator unosi potrebne 
podatke u formu koji se onda pohranjuju u bazi podataka tako da se od podataka sastavi 
upit te se taj upit proslijeduje bazi podataka. Nakon uspješnog upisa ispisuje se poruka 
o uspješnom unosu, zatvara se forma i dealociraju se objekti.
Odabirom Ažuriranja podataka iz forme se odabire željeno putovanje te se za njega upisuju novi podaci.
Od novih podataka sastavlja se upit koji se proslijeduje bazi podataka. Nakon izvršenja upita podaci za željeno
putovanje su promijenjeni, ispisuje se poruka o uspješnom ažuriranju te se forma zatvara i dealociraju se objekti.
 </p>

### 3.7. Administracija putnika

[![Screenshot_31.png](https://s22.postimg.cc/npfvqin5t/Screenshot_31.png)](https://postimg.cc/image/8gpycqth9/)

<p align="center"><i>Slika 7.  Dijagram aktivnosti za slučaj korištenja Administracija putovanja</i></p>
<p align="justify"><b>Dodavanje putnika na putovanje</b><br>
Iz glavne forme odabire se opcija "Dodavanje putnika na putovanje". Aplikacija 
sastavlja upit za prikaz svih buducih putovanja, taj upit se proslijeduje bazi podataka
koja vraca sva putovanja i prikazuje ih u formi. Zaposlenik odabire putovanje na koje želi dodati putnika, te 
popunjava potrebne podatke o putniku. Od unešenih podataka sastavlja se upit koji se prenosi bazi podataka.
Kada baza obradi upit koji joj je proslijeden putnik je dodan na putovanje, ispisuje se poruka o usješnom
dodavanju, zatvara se forma i dealociraju objekti.

<b>Brisanje putnika s putovanja</b><br>
Iz glavne forme odabire se opcija "Brisanje putnika s putovanja". Aplikacija stvara upit za ispis svih
buducih putovanja te ga proslijeduje bazi podataka. Baza podataka u formu vraca popis svih putovanja i ispisuje ih.
Zaposlenik odabire putnika koji je otkazao rezervaciju te odabirom i klikom na tipku aplikacija sastavlja 
upit koji u bazi podataka briše željenog putnika s tog putovanja. Nakon što se upit izvršio ispisuje se poruka o uspješnom
brisanju iz baze, zatvara se forma i dealociraju se svi objekti.
 </p>

### 3.8. Dodjela vodiča

![Dijagram aktivnosti za slučaj korištenja administracija putnika](https://s14.postimg.cc/xujwr3f4h/Dodjela_vodi_a.jpg)

<p align="center"><i>Slika 8.  Dijagram aktivnosti za slučaj korištenja Dodjela vodiča</i></p>
<p align="justify">Korisnik pokreće pregled svih stvorenih putovanja. Nakon korisnikovog pokretanja jednog od stvorenog putovanja incijalizira se forma stvorenog putovanja. Tokom inicijalizacije šalje se upit bazi podataka da se dohvate sva stvorena putovanja. Ta putovanja se pohranjuju unutar liste iz koje se vade podaci i prikazuju u određenih okvirima forme. Aktivnost "Prikazati stvorena putovanja", provjerava da li su dohvaćena sva putovanja. Prilikom upita i inicijalizacije provjerava se da li je dodijeljen vodič stavci putovanja. Ukoliko nije dodjeljen vodič, gumb "dodijeli" se osposobljava. Inicijalizacija forme je gotova. Ukoliko nije dodjeljen vodič, pritišće se gumb dodaj (eng. Add). Nakon pritiska gumba, inicijalizira se varijabla vodic i pohranjuje se vrijednost unutra. Šaljemo upit bazi podataka gdje ažuriramo vrijednost vodiča u tablici za stvorena putovanja. Ako je upit izvršen, korisnik zatvara formu i dealociraju se objekti. </p>

### 3.9. Stvaranje plana obilaženja

![Dijagram aktivnosti za slučaj korištenja Stvaranje plana obilaženja](https://s14.postimg.cc/97ev2bt4x/Stvaranje_plana_obila_enja.jpg)

<p align="center"><i>Slika 9.  Dijagram aktivnosti za slučaj korištenja Stvaranje plana obilaženja</i></p>
<p align="justify">Vodič se trenutno nalazi u pregledu svih stvorenih putovanja. Vodič otvara jednu stavku stvorenog putovanja. Otvaranjem stavke, aplikacija inicijalizira formu za stvorena putovanja. Šalje se upit za dohvaćanje svih stvorenih putovanja iz baze podataka. Rezultat upita se pohranjuje u listu "listaStvorenihPutovanja". Ukoliko nisu ispisana sva putovanja, radi se iteracija dok se ne ispišu sva putovanja. Nakon prikaza svih putovanja, vodič je u mogućnosti dodati plan obliaženja. Pokreće se forma plan obilaženja. Forma se inicijalizira i prikazuje. Vodič unosi destinaciju na Google Mapsu. Postavlja se marker i aplikacija pohranjuje brojčanu vrijednost longitude i latitude lokacije. Te vrijednosti se šalju Google Mapsu u obliku zahtjeva, Google Maps servis potom šalje odgovor koji ažurira korisnikovu(vodičevu) interakciju s mapom. Paralelno sa vodičevim slanjem zahtjeva, unose se vrijednosti poput trajanja obilaska, opisa obilaska i ukupna cijena za jednu destinaciju. Te vrijednosti se skupa sa longitudom i latitudom šalju u obliku upita bazi podataka. Baza podataka potom ažurira stavku stvorenog putovanja. Vodič pritišće gumb sačuvaj(eng. save) i zatvara forme.  </p>

## 4.**Dijagram klasa** 

[![Class_Diagram_We_Travel.jpg](https://s33.postimg.cc/945xy15zj/Class_Diagram_We_Travel.jpg)](https://postimg.cc/image/a6g4gkosr/)

<p align="center"><i>Slika 10. Dijagram klasa</i></p>

## 4.**ERA model** 

[![Era_We_Travel.png](https://s33.postimg.cc/i4f4vwu0v/Era_We_Travel.png)](https://postimg.cc/image/nfu1gmg3f/)

<p align="center"><i>Slika 11. ERA model</i></p>

***



