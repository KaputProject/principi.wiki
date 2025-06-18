# Namen projekta

Namen projekta je izdelava **administrativnega vmesnika** v obliki **namizne aplikacije**, ki omogoča:

- urejanje in pregled podatkov, do katerih običajni uporabniki nimajo dostopa
- testiranje funkcionalnosti API-jev in razčlenjevalnikov podatkov
- hitro odpravljanje težav in preverjanje pravilnosti vnosa podatkov

## Ciljne skupine uporabnikov

- **Administratorji**, ki pomagajo uporabnikom oz. strankam in skrbijo za podatkovno integriteto
- **Testna ekipa**, ki preverja delovanje sistema, razčlenjevalcev in API komunikacije

## Najpogostejši izzivi uporabnikov

- Napačno vneseni podatki v sistem
- Potreba po generiranju večje količine testnih podatkov
- Ročno testiranje delovanja razčlenjevalcev za PDF izpiske
- Pregled in popravljanje podatkov brez dostopa do baze
- Potreba po hitrem iskanju in filtriranju med več tisoč zapisi

---

# Opis rešitve

Rešitev je **namizna aplikacija**, ki prek internega API omogoča:

- **Nalaganje PDF izpiskov**, ki se pretvorijo v strukturiran JSON objekt  
  → omogoča testiranje razčlenjevalca in preverjanje pravilnosti izpisanih podatkov

- **Generiranje namišljenih podatkov** (uporabniki, računi, transakcije, lokacije)  
  → simulacija obremenitve sistema in testiranje večjega nabora funkcionalnosti

- **Pregleden uporabniški vmesnik** za:
  - pregled in filtriranje podatkov
  - urejanje in brisanje zapisov
  - testiranje API funkcij znotraj aplikacije

- **Ročni vnos lokacije** in prikaz odgovora Google Maps API v obliki JSON objekta

- **Pretvorbo valut** z uporabo Exchange Rate API-ja

---

# Funkcionalne zahteve

## Ključne funkcionalnosti

### Uvoz in obdelava bančnih izpiskov (PDF)

- Uporabnik naloži PDF izpisek v aplikacijo
- Izpisek se razčleni na strukturiran **JSON objekt** z naslednjimi podatki:
  - IBAN uporabnika
  - Osebni podatki
  - Seznam transakcij (datum, znesek, pošiljatelj/prejemnik, referenca, lokacija)
- JSON se izpiše na zaslon za namen testiranja in preverjanja pravilnosti

### Prijava in upravljanje uporabniških računov

- Prijava poteka z JWT žetonom prek vmesnika
- Ob uspešni prijavi admin lahko:
  - vidi vse uporabniške račune
  - ureja, dodaja in briše zapise
  - generira testne podatke
  - preverja delovanje API-jev in razčlenjevalcev

### Filtriranje podatkov

- **Uporabniki**: filtriranje po uporabniškem imenu
- **Lokacije**: filtriranje po naslovu, imenu in identifikatorju
- **Transakcije in izpiski**: filtriranje po računu, na katerega se nanašajo

### Generiranje testnih podatkov

- Uporabljena je bila knjižnica [kotlin-faker](https://github.com/serpro69/kotlin-faker)
- Dodatne generatorje smo razvili sami za kompleksnejše podatke
- Administrator določi število in vrsto podatkov prek obrazca
- Aplikacija pošlje HTTP zahtevo na interni API, ki shrani podatke v bazo

### Integracija z zunanjimi API-ji

- **Google Maps API**:
  - omogoča pošiljanje iskalnega niza (naslova)
  - vrne JSON odgovor, ki se izpiše v aplikaciji (ni prikaza zemljevida)
- **Exchange Rate API**:
  - omogoča izbiro izvorne valute in vrne aktualne tečaje za vse valute

---

# Sistemske zahteve

## Strojna oprema (za backend ali strežniške dele)

- **Minimalno**: 1-jedrni CPU, 2 GB RAM
- **Priporočeno**: 4-jedrni CPU, 8 GB RAM

## Programska oprema

- IntelliJ IDEA (priporočena različica: 2023.2+)
- JDK 21
- Kotlin 1.9.0

## Zunanji API-ji

- [Google Maps API](https://developers.google.com/maps/documentation)  
  → iskanje lokacij in testiranje geo-podatkov (odgovor v JSON obliki)

- [ExchangeRate-API](https://www.exchangerate-api.com)  
  → pridobivanje aktualnih tečajev valut

- **Interni API (JWT zaščiten)**  
  → omogoča manipulacijo podatkov in preverjanje dostopa uporabnikov

## Varnost

- Avtentikacija z uporabo **JWT žetonov**
- Šifriranje gesel (npr. `bcrypt` ali podobno)
- Preverjanje pravic in vlog znotraj API middleware sloja

---
