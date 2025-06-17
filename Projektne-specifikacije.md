# Namen projekta

Namen projekta je izdelava **administrativnega vmesnika**, ki omogoča:

- urejanje podatkov, do katerih običajni uporabniki nimajo dostopa
- testiranje funkcionalnosti API-jev in razčlenjevalnikov podatkov

## Ciljne skupine uporabnikov

- Administratorji, ki pomagajo uporabnikom oz. strankam
- Testna ekipa za preverjanje funkcionalnosti

## Najpogostejši izzivi uporabnikov

- Napačno vneseni podatki
- Potreba po dodajanju namišljenih podatkov za testiranje
- Urejanje ali dodajanje admin računov
- Potreba po hitrem urejanju večjih količin podatkov

---

# Opis rešitve

Naša rešitev je **namizna aplikacija**, ki omogoča:

- 🧾 **Nalaganje PDF izpiskov**, ki se pretvorijo v JSON objekt  
  → omogoča testiranje in ročno preverjanje pravilnosti razčlenjevanja

- 🧪 **Generiranje namišljenih podatkov** (uporabniki, računi, transakcije, lokacije)  
  → omogoča testiranje funkcionalnosti nad večjo količino podatkov

- 🖥️ **Intuitiven uporabniški vmesnik** za:
  - pregled podatkov
  - napredno filtriranje
  - urejanje in brisanje zapisov

---

# Funkcionalne zahteve

## Ključne funkcionalnosti

### Uvoz in obdelava bančnih izpiskov (PDF)

- Uporabnik naloži PDF izpisek
- Aplikacija izpiše strukturiran **JSON objekt**, ki vključuje izpiske in transakcije

### Prijava in upravljanje uporabniških računov

- Prijava z administrativnim računom
- Po prijavi admin:
  - vidi vse uporabnike
  - ureja, generira in briše podatke
  - testira API-je in razčlenjevalce

---

# Sistemske zahteve

## Strojna oprema (za strežnik oz. backend)

- **Minimalno**: 1-jedrni CPU, 2 GB RAM
- **Priporočeno**: 4-jedrni CPU, 8 GB RAM

## Programska oprema

- IntelliJ IDEA (priporočena različica: 2023.2+)
- JDK 21
- Kotlin 1.9.0

## Zunanji API-ji

- [Google Maps API](https://developers.google.com/maps/documentation/javascript/place)  
  → za iskanje lokacij in preverjanje geo-podatkov

- [ExchangeRate-API](https://www.exchangerate-api.com)  
  → za prikaz aktualnih tečajev valut

- **Interni API**  
  → za dostop do vseh podatkov uporabnikov (avtentikacija z JWT)

## Varnost

- Uporaba **JWT žetonov** za avtentikacijo uporabnikov
- Gesla so shranjena šifrirano (npr. bcrypt)

