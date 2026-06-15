# Pipeline di Correlazione Meteo-Energia

Pipeline dati end-to-end su **Databricks** che integra dati meteorologici e dati di
produzione energetica reale per prevedere la produzione di energia rinnovabile (solare)
nelle quattro macro-aree italiane (Nord, Centro, Sud, Isole).

Progetto sviluppato durante il tirocinio ITS, basato su due tracce collegate:
ingestione dati meteo (OpenMeteo) e correlazione con i dati energetici (ENTSO-E)
fino alla modellazione predittiva.

## Architettura

Il progetto segue la **Medallion Architecture** (Bronze → Silver → Gold):

- **Bronze** — dati grezzi, come arrivano dalle API, senza trasformazioni
- **Silver** — dati puliti, strutturati e conformi a uno schema
- **Gold** — dataset finale integrato, pronto per analisi e machine learning

## Sorgenti dati

- **OpenMeteo** — dati meteorologici (storici e real-time) via Archive API e Forecast API
- **ENTSO-E** — dati di produzione energetica reale via API REST (7 bidding zone italiane
  mappate sulle 4 macro-aree)

## Struttura dei notebook

### Pipeline OpenMeteo
- `00_bronze_bootstrap` — caricamento one-shot di 2 anni di storico (Archive API)
- `01_bronze_realtime` — ingestione oraria del giorno corrente (Forecast API)
- `02_silver_historical` — parsing JSON dello storico verso lo schema Silver
- `03_silver_realtime` — deduplication (Window) + Delta MERGE per le variazioni intra-day

### Pipeline ENTSO-E
- `bronze_entsoe` — chiamata API REST, 7 zone, 12 mesi di dati
- `silver_entsoe` — parsing XML, doppia aggregazione (media temporale + somma spaziale)
- `gold_entsoe` — join meteo-energia + analisi esplorativa (heatmap, scatter, profilo orario)
- `entsoe_feature_engineering` — feature cicliche (sin/cos) e di lag (1h, 24h, 48h)
- `entsoe_modeling` — addestramento e valutazione dei modelli

## Modellazione

Tre modelli addestrati sulla produzione solare (`solar_mw`), confrontati con una baseline
di persistenza (R² = 0.81):

| Modello | MAE (MW) | RMSE (MW) | R² | MAPE |
|---|---|---|---|---|
| Baseline | 368.09 | 716.22 | 0.81 | 49.94% |
| Regressione Lineare | 250.45 | 367.70 | 0.95 | 37.92% |
| Random Forest | 176.63 | 315.66 | 0.96 | 24.69% |
| XGBoost | 170.50 | 322.77 | 0.96 | 20.33% |

Split temporale (no random) per evitare data leakage: train giugno 2025 – marzo 2026,
test aprile – maggio 2026. XGBoost addestrato con early stopping (162 alberi).

## Sviluppi futuri

- Estensione ai 107 capoluoghi di provincia (già prevista dall'architettura)
- Arco temporale più ampio per migliorare la generalizzazione stagionale
- Gestione degli errori dello schedule tramite gap detection e backfill
- Migrazione del token ENTSO-E sui Databricks Secrets

## Note

Prototipo sviluppato su Databricks Free Edition. Il token ENTSO-E è gestito tramite
un file di configurazione separato, escluso dal versionamento tramite `.gitignore`.
In ottica di produzione andrebbe migrato sui Databricks Secrets.

## Presentazione
La presentazione del progetto è disponibile su Canva tramite il seguente link:
https://canva.link/13hxpyjicl8i1nc
