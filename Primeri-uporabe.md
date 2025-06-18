# Uporaba aplikacije za administratorje

## 1. Prijava v sistem

Aplikacija je namenjena zaposlenim oz. **administratorjem**, ki imajo svoje račune z dodatno **značko**, ki jim omogoča popoln dostop do vseh zahtevkov prek našega API-ja.

![login](images/Login.png)

---

## 2. Funkcionalnosti

### 2.1 Pregled podatkov

Ko je administrator prijavljen, ima dostop do:

- vseh **uporabnikov**
- **izpiskov transakcij** za posameznega uporabnika
- **lokacij**, kjer so bile opravljene transakcije

![podatki](images/Podatki.png)

---

### 2.2 Filtriranje podatkov

Za boljši pregled je omogočeno filtriranje po:

- **Uporabnikih** (po imenu)
- **Transakcijah** (po računu)
- **Lokacijah** (po imenu, naslovu ali identifikatorju)

---

### 2.3 Generiranje testnih podatkov

Za testne namene je na voljo funkcionalnost **samodejnega generiranja podatkov**.

Podprto je:

- **Generiranje uporabnikov**  
  → vpišemo število uporabnikov, ki jih želimo ustvariti.

- **Generiranje lokacij**  
  → vpišemo število lokacij za generiranje.

- **Generiranje računov**  
  → vpišemo število računov, ki jih želimo ustvariti.

- **Generiranje transakcij**  
  → vpišemo:
    - število transakcij
    - izberemo račun
    - določimo **spodnjo in zgornjo mejo** za znesek
    - določimo **odstotek** prihodnih in odhodnih transakcij

![podatki](images/GeneriranjeTransacij.png)

### 2.4 Testiranje API-jev in razčlenjevalnika

Aplikacija omogoča testiranje ključnih zunanjih API-jev ter internega razčlenjevalnika izpiskov.

#### Google Maps API

- Vnesemo iskalni niz (search string).
- Rezultat je prikazan kot **JSON objekt** v spodnjem oknu, ki ga lahko ročno urejamo.

#### Razčlenjevalnik izpiskov

- Naložimo datoteko (npr. bančni izpisek).
- Vnesemo **identifikator uporabnika** in **identifikator(je) lokacij**.
- Aplikacija vrne **JSON izpisek** skupaj z vsemi transakcijami, ki jih zazna.

#### Exchange Rate API

- Izberemo izvorno valuto (npr. `EUR`).
- Prikazani so tečaji za vse ciljne valute.
- Podatki se pridobijo iz **aktualnega API-ja** za devizne tečaje.


## 3. Dostop do API-ja

Administratorji imajo dostop do vseh API endpointov, ki omogočajo:
- pregled, urejanje in brisanje uporabnikov
- upravljanje lokacij in transakcij
---

## 4. Varnost

- Le administratorji z ustreznim **žetonom** (token) lahko dostopajo do teh funkcionalnosti.
- Prijava je zaščitena s preverjanjem veljavnosti JWT žetonov.
- Gesla so shranjena šifrirano (npr. bcrypt)
---

