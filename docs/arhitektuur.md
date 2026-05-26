# Projekt: Eesti Reddit kommuuni aktiivsuse ja teemade monitooring

## Äriküsimus
Millised teemad r/Eesti alamfoorumis tekitavad kõige rohkem arutelu ja millal on kasutajad aktiivseimad?

## Mõõdikud
1. **Postituste arv** – koguarv iga teema kohta.
2. **Kommentaaride arv** – sügavuse näitaja.
3. **Aktiivsus ajas** – postituste ja kommentaaride tiheus 15‑minutiste intervallidega.
4. **Kasutajate aktiivsus** – unikaalsete kasutajate arv igal teemal.

## Andmeallikad
- **Reddit JSON API**: `https://www.reddit.com/r/Eesti/new.json` (uueneb pidevalt, autentimata).
- **Polling‑intervall**: 15 minutit – inkrementaalne kogumine uute postituste ja kommentaaride jaoks.

## Andmevoog (skeem)
```mermaid
ygraph TD;
    API["Reddit JSON API"] -->|Pull| ETL;
    ETL -->|Transform| DB[(PostgreSQL)];
    DB -->|Query| BI[(PowerBI / Grafana])
```

### Etapid
1. **Pull** – skript, mis teeb GET‑päringu ja salvestab JSON.
2. **Extract** – JSON parseerimine, võtmeväärtused (postituse ID, teema, kasutaja, timestamp, kommentaarid).
3. **Transform** – normaliseerimine: ISO‑8601 ajad, tekstide puhastamine, teemade kategooriate määratlus.
4. **Load** – andmed salvestatakse PostgreSQL‑i tabelisse `posts` ja `comments`.
5. **Analytics** – SQL‑põhised päringud, mis arvutavad mõõdikuid ja genereerivad visualiseeringuid.

## Andmebaasi kihid
| Kih | Kirjeldus |
|-----|-----------|
| Raw | Algne JSON, salvestatud `raw_data` tabelisse. |
| Staging | Puhastatud ja struktureeritud andmed, mis on valmis analüüsiks. |
| Analytics | Optimeeritud vaated (materialized views) mõõdikute jaoks. |

## Tööjaotus
- **Data Engineer** – ETL‑skriptide loomine, andmebaasi skeemi haldamine.
- **Data Analyst** – SQL‑põhised päringud ja visualiseeringu loomine PowerBI/Grafana.
- **DevOps** – CI/CD (GitHub Actions), Docker‑i konteinerid, PostgreSQL‑i kontroller. |

## Riskid
1. **Rate limiting** – 15‑minutine polling võib ületada Redditi limiti; lahendus: `Retry‑After` header kontroll.
2. **Andmete kaotamine** – failide inkrementaalne salvestamine, backup‑plaan PostgreSQL‑is.
3. **Teemade kategooriate muutus** – teemad võivad olla dünaamilised; kasutame automaatset teema‑kategooria tuvastamist NLP‑ga.

## Privaatsus ja turve
- Kõik andmed on avalikud, kuid säilitame GDPR‑i nõudeid: ei salvestata isikuandmeid (kasutaja ID) ilma nõusolekuta.
- API‑päringud kasutavad HTTPS‑i.
- PostgreSQL‑is kasutatakse role‑based access control (RBAC).

---

**Järgmised sammud:**
1. Looge `src/pull_reddit.py` skript, mis teeb 15‑minutise polling‑intervalli.
2. Konfigureerige PostgreSQL‑i Docker‑container (`docker-compose.yml`).
3. Kirjutage SQL‑põhised päringud mõõdikute arvutamiseks.
4. Looge PowerBI raportid ja lisage need Moodle‑ile.
