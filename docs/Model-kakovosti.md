# Model kakovosti in specifikacija merjenja – FitLink

**Projekt:** FitLink – `backend/` in `webapp/`
**Postopek:** ISO/IEC 25040 · **Model:** ISO/IEC 25010:2023 · **Mere:** po vzoru ISO/IEC 25023
**Avtor:** Nino Gubič · **Verzija:** 1.0 (1. 12. 2026)

> Specifikacija. **Meritve še niso izvedene.**

---

## 1. Zahteve presoje

**Namen:** oceniti, ali FitLink dosega zahtevano kakovost pred širšo uporabo, in postaviti izhodišče za primerjavo po spremembah.

### 1.1 Nominalna obremenitev (predpostavka)

| Parameter | Vrednost |
|---|---|
| Dnevno aktivni uporabniki | 2.000 |
| Sočasno aktivni v najbolj obremenjeni uri (15 %) | 300 |
| Zahtevki na uporabnika | ≈ 0,17 / s (10 / min) |
| **Nominalna obremenitev λ** | **≈ 50 zahtevkov/s** |
| Testni podatki | obseg ciljne populacije (2.000 uporabnikov, 100 trenerjev, 6 mesecev zgodovine) |

### 1.2 Izbira karakteristik

| Karakteristika | Izbrano | Razlog |
|---|---|---|
| **Funkcionalna ustreznost** | **pravilnost** | trener mora videti pravilne podatke strank |
| **Učinkovitost delovanja** | **časovno obnašanje, zmogljivost** | klepet in nadzorna plošča delujeta skoraj v realnem času; en backend streže vsem uporabnikom |
| **Vzdrževalnost** | **testabilnost** | projekt se aktivno razvija, vsaka sprememba tvega regresije |



---

## 2. Specifikacija metrik

| Oznaka | Podkarakteristika | Metrika | Ustreza | Sprejemljivo | Ne ustreza |
|---|---|---|---|---|---|
| M1 | Pravilnost | delež uspešnih e2e testov | 100 % visoka prioriteta in ≥ 95 % skupaj | 90–95 %, brez neuspeha visoke prioritete | < 90 % ali neuspeh visoke prioritete |
| M2 | Časovno obnašanje | p95 odzivnega časa API pri λ | < 500 ms | 0,5–1 s | > 1 s |
| M3 | Časovno obnašanje | p99 odzivnega časa API pri λ | < 1 s | 1–2 s | > 2 s |
| M4 | Zmogljivost | največja vzdržna obremenitev | ≥ 100 req/s | 50–100 req/s | < 50 req/s |
| M5 | Testabilnost | stopnja avtomatizacije testov | ≥ 80 % | 50–80 % | < 50 % |

**Karakteristika** ustreza, če ustrezajo vse njene metrike; sprejemljiva, če nobena ne "ne ustreza".

### M1 – Delež uspešnih e2e testov (FCr-1-G)

- **Formula:** `A / B`; B = vsi e2e testi, A = testi, uspešni v prvem poskusu v vseh 3 zagonih.
- **Način:** WebdriverIO ([`e2e/web/`](../e2e/web/)) na izbranem commitu, sveže okolje (prazna baza + seed), 3 zagoni celotne zbirke **brez samodejnih ponovitev**; rezultat iz JUnit XML.
- **Pravila:** nestabilen (različen rezultat med zagoni) ali preskočen test = neuspeh. Pričakovani rezultat izhaja iz zahteve, ne iz obnašanja aplikacije.

### M2, M3 – p95 / p99 odzivnega časa (PTb-1-G, PTb-2-G)

- **Način:** k6 obremenitveni test, `constant-arrival-rate`, λ = 50 req/s, mešanica endpointov po pogostosti uporabe. 3 min ogrevanja (izločeno) + 10 min merjenja. Ločen računalnik za generator. 3 ponovitve, poroča se mediana; p95 skupaj in po endpointu.
- **Veljavnost:** dosežena hitrost ≥ 99 % ciljne, napake < 1 %, CPU generatorja < 70 %.

### M4 – Največja vzdržna obremenitev (PCa)

- **Formula:** najvišja obremenitev, pri kateri v ustaljenem stanju še velja p95 < 500 ms in napake < 1 %.
- **Način:** k6 test s stopnjami: od 50 req/s, korak +25 req/s, vsaka stopnja 5 min ustaljenega stanja; do prve neuspešne stopnje. Okolje kot pri M2. 3 ponovitve, poroča se najnižja.

### M5 – Stopnja avtomatizacije testov

- **Formula:** `A / B`; B = vsi funkcionalni testni primeri (ročni + avtomatizirani), A = avtomatizirani testni primeri.
- **Način:** popis vseh testnih primerov iz testne specifikacije ([Testni-scenariji-webapp.md](Testni-scenariji-webapp.md)) in avtomatizirane zbirke ([`e2e/web/`](../e2e/web/)); vsak testni primer se šteje enkrat, z oznako ročni / avtomatiziran.
- **Pravila:** avtomatiziran = izvede se in oceni brez človeka (zagon v CI, samodejna asercija). Primer z ročnim korakom (npr. vizualni pregled) = ročni. Unit testi se ne štejejo, ker so po definiciji avtomatizirani in bi delež umetno zvišali.

---

## 3. Preverjanje metrik

| | (a) Ali meri podkarakteristiko? | (b) Ali je merljiva? | (c) Vir mejne vrednosti |
|---|---|---|---|
| **M1** | Da – primerja dejanski in pričakovani izhod. Velja le za funkcije, ki jih zbirka pokriva | Da – zbirka, seed in CI obstajajo; izklopiti ponovitve | 29119-3 zahteva izstopni kriterij, vrednosti ne predpisuje → odločitev avtorja; 100 % pri prijavi/vlogah, ker napaka onemogoči aplikacijo |
| **M2** | Da – neposredna mera; p95, ker povprečje skrije počasne zahtevke. Brez internetne zakasnitve | Da – k6 in seed obstajata; pripraviti profil z ogrevanjem in večji seed | Nielsen: do 1 s uporabnik ne izgubi toka; 500 ms pusti rezervo. λ je predpostavka |
| **M3** | Da – zajame najpočasnejše zahtevke | Da – isti zagon, 30.000 vzorcev | 1 s Nielsen; 2 s = zaznan zastoj|
| **M4** | Da – zmogljivost = največja obremenitev, pri kateri so zahteve še izpolnjene; stopnje so neodvisne od hitrosti naraščanja | Da – obstoječi stresni test (≈ 190 req/s) dokazuje izvedljivost; preoblikovati v stopnje | 2 × λ rezerva za konice in rast |
| **M5** | Delno – testabilnost vključuje učinkovitost izvajanja testov; avtomatiziran test se izvede brez človeškega napora in ob vsaki spremembi. Omejitev: je procesna mera (odvisna tudi od vložka ekipe) in ne meri kakovosti testov | Da – ročni scenariji in e2e zbirka obstajata; pripraviti popis testnih primerov z oznako | odločitev avtorja: regresijske teste je smiselno avtomatizirati, ročno ostane raziskovalno in uporabniško testiranje (≈ 20 %) |

---

## 4. Načrt presoje

- **Okolje:** ločen testni računalnik (backend + MongoDB v Dockerju z omejitvami virov), ločen generator obremenitve, testni Firebase projekt, push obvestila izklopljena, vse na istem commitu.
- **Priprava:** operativni profil endpointov, k6 profila (obremenitveni, stopnje), večji seed, e2e brez ponovitev, popis testnih primerov za M5.
- **Vrstni red:** M5 → M1 (3×) → M2, M3 (3×) → M4 (3×). Pred vsakim k6 testom ponovni zagon kontejnerjev in ponastavitev podatkov.
- **Rezultati:** poglavje 5; surovi podatki (JUnit XML, k6 povzetki, popis testnih primerov za M5) s commit hashem.

---

## 5. Izvedba presoje

| Metrika | Izmerjeno | Razred | Opomba |
|---|---|---|---|
| M1 | | | |
| M2 | | | |
| M3 | | | |
| M4 | | | |
| M5 | | | |

