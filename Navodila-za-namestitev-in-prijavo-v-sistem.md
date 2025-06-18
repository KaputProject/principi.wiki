# Navodila za razvijalce

Ta dokument opisuje, kako nastaviš in zaženeš projekt lokalno v okolju **IntelliJ IDEA**.

---

## 1. Namestitev in zagon

### 1.1 Kloniranje repozitorija

Najprej kloniraj repozitorij v lokalno mapo:

```bash
git clone <REPOZITORIJ_URL>
cd <ime-mape>
```

---

### 1.2 Nastavitev okolja

- Ustvari datoteko `.env` v korenu projekta.
- Vsebino vzorčne datoteke `.env.example` kopiraj v `.env`.
- Izpolni vsa manjkajoča oziroma prazna polja (npr. API ključi, gesla, poti do map itd.).

---

### 1.3 Sistemske zahteve

Pred zagonom preveri naslednje konfiguracije:

- **JDK:** Verzija **21**
- **Kotlin:** Verzija **1.9.0**
- **IDE:** IntelliJ IDEA (priporočena različica 2023.2 ali novejša)
- **Dodatki:** Preveri, da imaš nameščene naslednje IntelliJ plugine:
    - Kotlin
    - Gradle (če ni že vključeno)

---

### 1.4 Zagon namizne aplikacije

1. Odpri projekt v IntelliJ.
2. Nastavi `MainUIKt` kot **main class** v zagonski konfiguraciji.
3. Zaženi aplikacijo s klikom na gumb ▶️ ali s tipko `Shift + F10`.

Slika:

![Run project](images/runProject.png)

---

## 2. Zagon Kotlin strežnika

Projekt vključuje lokalni strežnik za obdelavo datotek (npr. razčlenjevanje PDF izpiskov).

### 2.1 Aktivacija strežnika

1. V `main()` funkciji **odkomentiraj** naslednji vrstici:

```kotlin
val server = PdfFileTransfer()
server.startServer()
```

2. Nato zaženi program (kot običajno).

Slika:

![Run Server](images/zagonStrežnika.png)

---

## 4. Pogoste težave in nasveti

- Če projekt ne prepozna glavnega razreda:
    - Preveri, da imaš pravilno označen `MainUIKt` kot zagonski razred.
    - Ponovno poženi `Gradle Sync`.
- Če aplikacija ne deluje kot pričakovano:
    - Preveri, ali si pravilno nastavil `.env`.
    - Preveri terminal za morebitne napake.

---

