# Riskid, privaatsus ja turve

## Riskid
- **Andmeallikate kättesaadavuse katkestused** – API või failide ajutine mittetoimimine võib viia andmete puudumisega. *Lahendus*: monitoorimise seadistamine ja varuühenduste loomine.
- **Vigased transformatsioonid** – vale skript võib tuua vales vormis andmeid. *Lahendus*: unit‑testide kirjutamine ja CI‑pipeline integreerimine.
- **Andmete ülekandmise viivitused** – suurte failide või API päringute puhul võivad tekkida aeglased ühendused. *Lahendus*: asünkroonne töötlemine ja back‑pressure mehhanismid.

## Privaatsus
- Andmeallikad, mis sisaldavad isikuandmeid, tuleb käsitleda GDPR‑iga kooskõlas. *Vajalikud sammud*:
  - Anonüümsuse või pseudonüümise rakendamine enne andmete salvestamist.
  - Ligipääsu kontroll – ainult volitatud kasutajad saavad andmeid vaadata.

## Turve
- **Autentimine ja autoriseerimine** – API‑ga suhtlemisel kasutage OAuth2 või JWT. 
- **Andmekrüpteerimine** – puhkeolekus (TLS) ja salvestamisel (AES‑256). 
- **Audit‑logid** – logige kõik andmete lugemine, kirjutamine ja muutmine.

## Kuidas kontrollida
1. **Käivitage testkäsud** `pytest tests/` – veenduge, et kõik turve‑ ja privaatsus‑testid läheneb.
2. **Kontrollige logisid** – otsige ebaseaduslikke ligipääsuproove.
3. **Kasutage CI‑pipeline** – lisage `security-scan` tööriist, mis tuvastab nõrkused.


