### API Platforme za Studente

---

#### Pregled

API platforme za studente dizajniran je kao pozadinski sistem za sveobuhvatnu aplikaciju koja olakšava studiranje na fakultetima. Primarne funkcionalnosti uključuju registraciju korisnika, prijavu i upravljanje studentskim poslovima. API je modularan, omogućavajući fleksibilnu autorizaciju zasnovanu na roli za razne slučajeve upotrebe. Ovo omogućava prilagođeno iskustvo u zavisnosti od rola korisnika i dozvola.

#### Sadržaj

1. [API Endpoints](#api-endpoints)
2. [Autentifikacija i Autorizacija](#autentifikacija-i-autorizacija)
3. [Upravljanje Korisnicima](#upravljanje-korisnicima)
4. [Upravljanje Poslovima](#upravljanje-poslovima)
5. [Upravljanje Kategorijama i Poljima](#upravljanje-kategorijama-i-poljima)
6. [Paketi i Pristup Zasnovan na Ulogama](#paketi-i-pristup-zasnovan-na-ulogama)
7. [Rukovanje Greškama](#rukovanje-greškama)

---

### Autentifikacija i Autorizacija

API koristi sveobuhvatan sistem autorizacije kako bi obezbedio siguran pristup. Svaki endpoint je zaštićen kontrolom pristupa zasnovanom na ulogama (RBAC), koja određuje koje akcije korisnici mogu da preduzimaju na osnovu njihovih uloga.

- **JWT Tokeni**: Koriste se za autentifikaciju korisnika.
- **Autorizacija Zasnovana na Ulogama**: Svaka uloga ima specifične dozvole koje se mogu modifikovati po potrebi.

### Upravljanje Korisnicima

Korisnici moraju da se registruju i prijave kako bi pristupili platformi. Prilikom registracije, korisnici moraju da popune sve neophodne informacije koje su kategorizovane i validirane na osnovu korisničkog paketa.

- **Registracija**: Novi korisnici moraju da popune obavezna polja koja se mogu razlikovati u zavisnosti od izabranog paketa.
- **Prijava**: Korisnici se autentifikuju pomoću email-a i lozinke da bi dobili JWT token.
- **Upravljanje Profilom**: Korisnici mogu da ažuriraju svoje profile, koji su validirani kako bi se osiguralo da su sva potrebna polja ispravno popunjena.

### Upravljanje Poslovima

Platforma omogućava studentima da kreiraju i upravljaju poslovima. Poslovi su centralna funkcionalnost platforme, omogućavajući studentima da se angažuju u raznim aktivnostima vezanim za fakultet.

- **Kreiranje Poslova**: Korisnici mogu da kreiraju nove poslove, specificirajući neophodne detalje.
- **Upravljanje Poslovima**: Korisnici mogu da ažuriraju, pregledaju i brišu svoje poslove po potrebi.

### Upravljanje Kategorijama i Poljima

Polja su grupisana u kategorije koje su dinamički dostupne u zavisnosti od korisničkog paketa. Ovaj modularni pristup omogućava fleksibilnost u prikazivanju relevantnih polja korisnicima.

- **Kategorije**: Grupe povezanih polja.
- **Polja**: Individualne tačke podataka koje korisnici moraju da popune. Polja mogu biti obavezna ili opcionalna u zavisnosti od paketa.

### Paketi i Pristup Zasnovan na Ulogama

Platforma podržava više paketa, od kojih svaki nudi različit set funkcionalnosti i nivoa pristupa. Uloge određuju koje akcije korisnici mogu da preduzimaju.

- **Paketi**: Definišu koje su funkcionalnosti dostupne korisnicima.
- **Uloge**: Određuju dozvole za razne akcije, koje se mogu prilagođavati.

### Rukovanje Greškama

API pruža jasne i konzistentne poruke o greškama kako bi korisnici i developeri razumeli sve probleme koji se pojave.

- **400 Bad Request**: Greške u validaciji ili nedostajući podaci.
- **401 Unauthorized**: Nevalidan ili nedostajući autentifikacioni token.
- **403 Forbidden**: Nedovoljno dozvola za traženu akciju.
- **404 Not Found**: Resurs nije pronađen.
- **422 Unprocesable Entity**: Prosledenji podaci nisu validni.
- **500 Internal Server Error**: Neočekivane greške na serveru.

---

### Zaključak

API platforme za studente predstavlja robustno i fleksibilno backend rešenje za upravljanje registracijom korisnika, prijavom i poslovima, prilagođeno za podršku studiranju na fakultetima. Sa jakim fokusom na sigurnost i modularnost, pruža skalabilnu osnovu za izgradnju sveobuhvatne platforme za studente.