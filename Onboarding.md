

// ============================================================
// ONBOARDING
// ============================================================

**1. Kratka dobrodošlica**  
Jedan ekran o tome što aplikacija radi (katalog, wishlist, statistike slušanja). 

**2. Povezivanje servisa (sve preskočivo)**

-   **Last.fm**: dovoljno je korisničko ime. S javnim API ključem čitaš scrobblove javnog profila. Odmah provjeri postoji li profil i prikaži broj scrobblova.
-   **Discogs**: korisničko ime za javnu kolekciju i wantlist, ili OAuth ili osobni token ako je kolekcija privatna. Autentificirani zahtjevi imaju i veći rate limit.
- TODO: RateYourMusic i Album of the Year integracija za korisnikove preference.



**3. Uvoz postojećih podataka**  
Ovo je najvažniji korak. Ponudi izvore:

-   **Discogs kolekcija** u katalog, **Discogs wantlist** u wishlist (action: buy).
-   **Last.fm povijest** u `Listen`, plus najslušaniji albumi i izvođači kao početni katalog. Korisnik bira koliko unatrag (npr. zadnja godina ili sve).
-   **Lokalna glazbena mapa**: ako datoteke imaju MusicBrainz ID-eve u tagovima (npr. iz Picarda), uparivanje je gotovo sigurno. Postavljanje samih mapa glazbenih "librarya".
	- Za svaku mapu: folder selector + upis imena pored (default: "My Music") 
-   **CSV** za ručne popise.

Uvoz traje dugo jer MusicBrainz dopušta otprilike jedan zahtjev u sekundi. Zato neka radi u pozadini s prikazom napretka, da se može prekinuti i nastaviti, i da korisnik može koristiti aplikaciju dok traje.

**4. Pregled nesigurnih uparivanja**  
Last.fm radi po imenima, pa će dio albuma i izvođača biti upitan (isto ime, više izvođača, deluxe izdanja). Prikaži ih kao kartice („Je li ovo taj album?“) s 2–3 kandidata, opcijom „preskoči“ i potvrdom za sve odjednom kad je sigurnost visoka. To se ne mora riješiti odmah: neka ostane kao lista „za pregled“ koju korisnik obrađuje kasnije.

**5. Postavke s razumnim zadanim vrijednostima**

-   Jezik biografija,  format datuma.
-   Učestalost sinkronizacije i ponašanje pri sinkronizaciji: ne prepisuje ručno uređena polja (`locked_fields`).

**6. Privatnost i podaci**  
Jedna rečenica o tome što se sprema i odakle, plus mogućnost izvoza i brisanja svega. Naglasiti da je korisnik odgovoran za svoje glazbene datoteke i da ne podrzavamo ilegalne audio datoteke (piratiranje). Naglasiti da ni u jednom trenutku se sadrzaj korisnikovih datoteka ne dijeli s nama.

Opća pravila: svaki korak osim prvog je preskočiv, a onboarding se može nastaviti kasnije iz postavki. Korisnik bi nakon minute trebao vidjeti barem nešto svoje, makar dok uvoz još traje.

Za shemu bi ovo značilo nekoliko dodataka: polja postavki u `User`, entitet **ImportJob** (izvor, status, napredak, greške) i entitet **MatchCandidate** za nesigurna uparivanja (vanjski podatak, kandidati, sigurnost, status pregleda). 

U pozadini nakon zadnjeg ekrana se generiraju privatni i javni kljucevi za korsitenje iroh p2p glazbenog streamanja.
<!--stackedit_data:
eyJoaXN0b3J5IjpbMjAyMzI1MTg5Ml19
-->