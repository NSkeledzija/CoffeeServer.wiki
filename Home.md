h1. CoffeeServer

h2. Repozitorij

https://github.com/NSkeledzija/CoffeeServer

h2. Opis projekta

Projekt se bavi kreiranjem sustava koji bi služio olakšanju narudžbe i distribucije Julius Meinl kapsula. Ideja je naučiti podići relativno složen web sustav od nule te proučiti sve moguće probleme kod spajanja više platformi (Linux server, Windows PC, Windows phone, Android).

h2. Tehnologije:  

Na serverskoj strani je odabrano korištenje Node.js okoline za serviranje web aplikacije. Node.js je okruženje koje interpretira javascript te nudi mogućnost korištenja mase (hrpetine) plug-inova i izbjegava ružni php. Front-end je trenutno napravljen korištenjem Jade templating enginea, i Bootstrap stylesheetova.
 
h2. REST arhitektura 

!dijagram.png!

Iznad je prikazan dijagram HTTP ruta koje server trenutno podrzava i koristi.

h2. Back-end arhitektura

Back-end aplikacija napravljena je u Node.js okolini koja omogućava izvršavanje Javascript koda na serveru. https://nodejs.org/en/
Unutar okvira Node.js-a postoje opet brojni frameworkovi i moduli za izradu web aplikacija. Ovdje je odabran Express 4.x framework. http://expressjs.com/en/. 

h2. Front-end dizajn

*Login*

Ova stranica servira formu za upis emaila i sifre. Ako se posalju podaci korisnika koji postoji u bazi server vraca session cookie koji omogucava daljnje koristenje stranica koje zahtijevaju autentifikaciju.

!Login.png!

*Registration*

Ova stranica servira formu za kreiranje novog korisnika. Ako su uneseni ispravni podaci server registrira novog korisnika u bazu.

!Registration.png!

*Dashboard*

Ova stranica korisniku nudi opcije pretrazivanja povijesti narudzbi, opcije korisnickog racuna, link na formu za narucivanje i slicno.

!Dashboard.png!

*History*

Stranica koja ce prikazivati povijest narudzbi.

!History.png!

*Ordering*

Ova stranica korisniku servira formu za kreiranje narudzbe kavica.

!Ordering.png!

*Order list*

U admin modu, ova stranica nudi uvid u sve narudzbe.

!Order_list.png!

*User list*

U admin modu, ova stranica nudi uvid u sve korisnike.

!User_list.png!