# Invasi della Capitanata

Archivio storico e interfaccia web statica sui livelli e sulla disponibilità idrica giornaliera dei quattro principali invasi gestiti dal Consorzio per la Bonifica della Capitanata:

- **Occhito** (fiume Fortore)
- **Marana Capacciotti** (torrente Marana Capacciotti)
- **Capaccio** (torrente Celone)
- **San Pietro sull'Osento** (torrente Osento)

## Funzionalità

- Riepilogo della situazione attuale per invaso con percentuale sulla capacità utilizzabile, confronto rispetto all'anno precedente e media storica dello stesso giorno dal 2018.
- Grafico di confronto annuale sovrapposto per leggere cicli stagionali e siccità.
- Serie storica giornaliera interattiva (disponibilità in Mm³, percentuale di capacità, livello in m s.l.m.) con selezione del periodo e degli invasi.
- Tabelle di minimi/massimi storici e medie annuali.
- Mappa interattiva con perimetro della provincia di Foggia e galleria fotografica.
- Esportazione completa dei dati in formato CSV e XLSX.

## Struttura del repository

- `index.html`, `assets/`: sito statico (HTML, CSS, JavaScript con Chart.js e Leaflet).
- `scripts/fetch_data.py`: scarica in modo incrementale le rilevazioni giornaliere dall'API GESI in `data/raw/`.
- `scripts/build_dataset.py`, `scripts/xlsx_writer.py`: elaborano i file grezzi e generano `data/levels.csv`, `data/levels.xlsx`, `data/levels.js` e `data/stats.json`.
- `scripts/fetch_province_geo.py`: estrae e semplifica il perimetro della provincia di Foggia (`data/geo/foggia.geojson`).
- `data/`: archivio delle rilevazioni giornaliere (`data/raw/`), metadati degli invasi (`data/reservoirs.json`) e dataset generati.

## Uso locale

Requisiti: Python 3.12+.

```bash
pip install -r requirements.txt
bash scripts/run.sh
python3 -m http.server 8000
```

Apri quindi `http://localhost:8000` nel browser. Per visualizzare il sito con i dati già presenti nel repository è sufficiente avviare `python3 -m http.server 8000`.

## Fonti e licenze

- **Dati idrometrici:** [Consorzio per la Bonifica della Capitanata — GESI](https://www.bonificacapitanata.it/disponibilita-idrica/) (`https://gesi.bonificacapitanata.it/api/v1/open_data/levels`). I dati sono provvisori e soggetti a revisione; eventuali giorni mancanti riflettono lacune reali nella sorgente.
- **Confini provinciali:** [openpolis/geojson-italy](https://github.com/openpolis/geojson-italy).
- **Fotografie:** Wikimedia Commons con relative attribuzioni e licenze riportate in `data/reservoirs.json` e nel piè di pagina del sito.
