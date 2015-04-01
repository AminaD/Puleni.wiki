## Zahtjevi i specifikacija aplikacije po modulima

####1. System module
- Tipovi korisnika u sistemu su:

         1. Gost korisnik 
         2. Registrirani korisnik
- Privilegije registriranih korisnika u sistemu su: 

          1. Standardni korisnik 
          2. Administrator

####2. Registration and login module

- Gost korisnik može odabrati registrirati se ili prijaviti se na sistem.
- Sistem omogućava registraciju gosta kao novog korisnika. Pri tome gost unosi sljedeće podatke: korisničko ime i željeni password.
- Korisnička imena bi trebala biti jedinstvena, a password hashiran.
- Registrirani korisnik se prijavljuje na sistem upotrebom svog korisničkog imena i passworda.
- Banovani korisnik ne može se prijaviti na sistem.


####3. User module
- Registrirani korisnik može koristiti funkcije ratinga, učestvovanja u forumima te odjave sa sistema.



####4. Admin module
- Korisnik administrator ima pravo pristupa administratorskom dijelu sistema.
- Administratorski dio sistema omogućava:

        1. pregled i uređivanje korisničkih naloga - njihovo izlistavanje, pretraživanje, filtriranje,
           izmjenu korisničkog opisnog teksta, korisničkog imena, banovanje i skidanje bana za korisnika. 
        2. dodavanje, izmjena i brisanje svih vrsta novosti na stranici 
        3. dodavanje, izmjena i brisanje tema na forumu i njihovih komentara.

- Administrator ne može banovati drugog administratora.
- Administrator ne može smanjiti sam sebi privilegije


####5. Feed module
- Svi korisnici imaju pristup feedu na početnoj stranici koji izlistava najnovije dodane programe vjezbanja, ishranu itd.

####6. Q&A module
- Gost korisnik može pristupiti, tj. čitati već postavljena pitanja, i odgovore na njih.
- Registrirani korisnik može čitati već postavljena pitanja, i odgovore na njih, kao i postaviti pitanje. Pitanje 
  se sastoji od naslova, sadržaja pitanja i liste ključnih riječi. Korisnik ne može objaviti pitanje koje ne  
  sadrži makar jedno od navedenog.
- Administrator može postaviti uređivati sadržaj tuđih pitanja i odgovora, obrisati pitanje, obrisati odgovor. - 
- Za svako pitanje pohranjuju se podaci o: autoru, vremenu objave.
- Registrirani korisnik može postaviti odgovor na bilo koje otvoreno pitanje.
- Svaki registrirani korisnik može prijaviti pitanje ili odgovor adminstraciji.

####7. Search module
- Svi korisnici, bilo da su ulogovani ili prijavljeni kao gost, mogu koristiti funkciju pretraživanja sadržaja, bilo da se radi o programima ishrane, vježbi ili postavljenim pitanjima.
- Pretraga se može obavljati po ključnim riječima.

####8. Rating module
- Registrirani korisnici mogu ocijeniti neki program ishrane.

####9. Schedule module



## Entity-Relationship dijagram
![ERD dijagram](https://cloud.githubusercontent.com/assets/6910454/6935259/e634066a-d842-11e4-93d1-38f19d66a624.png)



## Specifikacija korištenja web servisa  

- Content Type :
	application/json

- Body:
	primjer json body za trainings

	{
	  "training": {
	  "name": "testiramo update",
	  "rating": "10",
	  "description": "uspjesan update"
	  }	

	}


API requests:

=> Pregled svih treninga

	url: https://fitandhealty-neidmbasic1.c9.io/trainings
	method: GET
	body: not needed

=> Pregled treninga po id-u

	url: https://fitandhealty-neidmbasic1.c9.io/trainings/id
	method: GET
	body: not needed

=> Kreiranje treninga

	url: https://fitandhealty-neidmbasic1.c9.io/trainings
	method: POST
	body: korištenje json body

=> Izmjena treninga

	url: https://fitandhealty-neidmbasic1.c9.io/trainings/id
	method: UPDATE
	body: korištenje json body

=> Brisanje treninga

	url: https://fitandhealty-neidmbasic1.c9.io/trainings/id
	method: DELETE
	body: not needed