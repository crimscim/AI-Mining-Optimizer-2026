# AI-Mining-Optimizer-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

> **Ikke finansiell rådgivning.** All data i koden er faste eksempler. Ingenting her er et investeringsgrunnlag, og ingen ekte handel utføres.

## Hva repoet er ment å bli

AI-Powered Mining Profitability Optimizer - Maximize your mining income in 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`optimizer.py` har `find_best_coin()` som returnerer faste eksempeltall (mynt, hashrate, daglig fortjeneste og anbefaling). Koden har en kommentar om at ekte lønnsomhetslogikk mangler.

## Kjente mangler

- Tallene er eksempler og ikke utregnet fra strøm-, maskin- eller markedsdata.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python optimizer.py
```

Nåværende kode importerer ingen eksterne pakker, så `pip install -r requirements.txt` er ikke nødvendig for å kjøre den. Pakkene er listet for planlagt videreutvikling.

## Struktur

```
├── optimizer.py
├── requirements.txt
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Hent ekte data om vanskelighetsgrad og pris
- [ ] Regn ut lønnsomhet med strømpris og maskinvare som parametre
- [ ] Legg til tester av beregningen

## Lisens

MIT. Se `LICENSE`.
