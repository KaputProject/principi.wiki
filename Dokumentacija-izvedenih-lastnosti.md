# 4) Dokumentacija izvedenih lastnosti (ang. Feature)

V tem dokumentu so podrobno opisane ključne funkcionalnosti aplikacije, implementirane z namenom izboljšanja uporabniške izkušnje, varnosti in testiranja. Vsaka funkcionalnost je opisana z vidika namena in tehnične implementacije.

---

## 1. Avtentikacija uporabnika (JWT)

**Namen implementacije:**  
Zagotavljanje varnega dostopa do API-jev z uporabo žetonov (tokenov), ki preverjajo identiteto uporabnika.

**Način implementacije in uporaba:**
- Avtentikacija je implementirana z uporabo JWT (JSON Web Token) v datoteki `backend/middleware/authenticate.js`.
- Ob uspešni prijavi ali registraciji se uporabniku izda JWT žeton.
- Za dostop do zaščitenih poti mora biti vključen HTTP header:  
  `Authorization: Bearer <token>`.
- Middleware preveri veljavnost JWT in doda podatke o uporabniku v `req.user`.
- Ta objekt `req.user` se uporablja za preverjanje pravic uporabnika (npr. ali je lastnik vira, ali ima administratorske pravice ipd.).

---

## 2. Lastnosti aplikacije (CRUD operacije)

**Namen implementacije:**  
Omogočiti administratorju upravljanje vseh entitet v aplikaciji prek API-jev (ustvarjanje, brisanje, posodabljanje, vpogled).

**Način implementacije in uporaba:**
- Administrator lahko prek namizne aplikacije ali API-jev:
  - **Ustvarja** nove zapise,
  - **Ureja** obstoječe podatke,
  - **Briše** neželene ali napačne podatke,
  - **Pregleduje** podatke in podrobnosti vsake entitete.
- Uporabljene so REST končne točke z metodami `GET`, `POST`, `PUT`, `DELETE`.

---

## 3. Generacija podatkov

**Namen implementacije:**  
Testiranje aplikacije z uporabo naključno generiranih (ponarejenih) podatkov.

**Način implementacije in uporaba:**
- Uporabljena je bila knjižnica [kotlin-faker](https://github.com/serpro69/kotlin-faker) za generacijo podatkov.
- Za dodatne primere, kjer knjižnica ni zadostovala, smo razvili lastne generatorje podatkov.
- Administrator vnese število želenih zapisov in opcijske lastnosti za bolj prilagojeno generacijo.
- Po oddaji obrazca se pošlje HTTP zahteva na API, ki shrani generirane podatke v bazo.

---

## 4. Razčlenjevalnik datotek (Parser)

**Namen implementacije:**  
Samodejno razčlenjevanje PDF datotek (npr. bančnih izpiskov) za hitrejši uvoz podatkov.

**Način implementacije in uporaba:**
- Uporabnik naloži PDF datoteko, ki se začasno shrani.
- Po nalaganju se datoteka pošlje razčlenjevalniku, ki iz nje prebere ključne podatke:
  - IBAN uporabnika
  - Osebne podatke
  - Seznam transakcij z:
    - datumom
    - zneskom
    - pošiljateljem/prejemnikom
    - referenčno številko
    - naslovom ali identifikatorjem lokacije
- Razčlenjeni podatki se pretvorijo v JSON, ki se izpiše na zaslon v namizni aplikaciji za preverjanje pravilnosti.

---

## 5. Uporaba zunanjih API-jev

### 5.1 Google Maps API

**Namen implementacije:**  
Preverjanje lokacijskih podatkov s pomočjo iskalnika.

**Način implementacije in uporaba:**
- Administrator vnese iskalni niz (npr. naslov).
- Sistem pošlje poizvedbo na Google Maps API.
- API vrne JSON objekt z informacijami o lokaciji (npr. koordinate, formatiran naslov ipd.).
- Ta JSON se izpiše neposredno v namizni aplikaciji za preverjanje pravilnosti – **zemljevid se ne izriše**.

### 5.2 Exchange Rate API

**Namen implementacije:**  
Pridobivanje aktualnih valutnih tečajev za pretvorbo valut pri transakcijah.

**Način implementacije in uporaba:**
- Administrator izbere izvorno valuto.
- Sistem pošlje poizvedbo na Exchange Rate API.
- API vrne JSON z aktualnimi tečaji glede na izbrano valuto.
- Tečaji se prikažejo v namizni aplikaciji in uporabijo za pretvorbo zneskov.

---

## 6. Filtiranje podatkov

**Namen implementacije:**  
Omogočiti hitro iskanje po podatkih z uporabo različnih kriterijev.

**Način implementacije in uporaba:**
- Administrator vpiše filter (npr. iskalni niz).
- Filtiranje je omogočeno za več entitet:
  - **Uporabniki**: po uporabniškem imenu
  - **Lokacije**: po naslovu, imenu ali identifikatorju
  - **Transakcije/Izpiski**: po številki računa, na katerega se nanašajo
- Filtiranje se izvaja z uporabo query parametrov v API klicih (`?query=...`) in ustreznim iskanjem na strežniku.

---
