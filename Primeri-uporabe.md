# 📘 Uporaba aplikacije za administratorje

## 1. Prijava v sistem

Aplikacija je namenjena zaposlenim oz. **administratorjem**, ki imajo svoje račune z dodatno **značko**, ki jim omogoča popoln dostop do vseh zahtevkov prek našega API-ja.

![login](images/login.png)

---

## 2. Funkcionalnosti

### 2.1 Pregled podatkov

Ko je administrator prijavljen, ima dostop do:

- vseh **uporabnikov**
- **izpiskov transakcij** za posameznega uporabnika
- **lokacij**, kjer so bile opravljene transakcije

![podatki](images/podatki.png)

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

---

## 3. Dostop do API-ja

Administratorji imajo dostop do vseh API endpointov, ki omogočajo:
- pregled, urejanje in brisanje uporabnikov
- upravljanje lokacij in transakcij
---

## 4. Varnost

- Le administratorji z ustreznim **žetonom** (token) lahko dostopajo do teh funkcionalnosti.
- Prijava je zaščitena s preverjanjem veljavnosti JWT žetonov.

---

