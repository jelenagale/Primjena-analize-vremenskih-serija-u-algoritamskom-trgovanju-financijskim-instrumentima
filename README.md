# Primjena-analize-vremenskih-serija-u-algoritamskom-trgovanju-financijskim-instrumentima
U radu su proučeni postupci analize vremenskih serija (ARIMA, Holt-Wintersova metoda i Prophet model). Prikupljeni su povijesni podatci o cijenama indeksa S&amp;P 500 (^GSPC) i dionice AAPL te je ostvaren sustav za predviđanje koji objedinjuje sva tri modela. Vrednovanje je provedeno mjerama MAE, RMSE i MAPE, a rezultati su uspoređeni i analizirani.

# Predviđanje cijena dionica – usporedba ARIMA, Holt-Winters i Prophet modela

Završni rad iz područja analize vremenskih serija. Cilj je usporediti tri klasična modela predviđanja na cijenama zatvaranja **S&P 500** (`^GSPC`) i **Apple** (`AAPL`) za razdoblje 2018–2025.

---

## Struktura projekta

```
projekt/
│
├── data/                          # generirano pokretanjem notebookova
│   ├── sp500_processed.csv        # cijene + dnevni prinosi S&P 500
│   ├── aapl_processed.csv         # cijene + dnevni prinosi AAPL
│   ├── *_preds.csv                # spremljene predikcije pojedinih modela
│   ├── rezultati_*.csv            # tablice usporedbe metrika
│   └── *.png                      # sve generirane vizualizacije
│
├── 01_EDA_improved.ipynb          # Explorativna analiza podataka
├── 02_preprocessing_improved.ipynb # Stacionarnost, ACF/PACF, train/test split
├── 03_arima_improved.ipynb        # ARIMA model
├── 04_holtwinters_improved.ipynb  # Holt-Winters Exponential Smoothing
├── 05_prophet_improved.ipynb      # Prophet (Meta)
├── 06_evaluation_improved.ipynb   # Usporedba sva tri modela + Naive baseline
│
├── requirements.txt               # Python ovisnosti
└── README.md                      # ovaj dokument
```

---

## Brzo postavljanje

```bash
# 1. Stvorite virtual environment
python3 -m venv venv
source venv/bin/activate              # Linux/macOS
# venv\Scripts\activate                # Windows

# 2. Instalirajte ovisnosti
pip install -r requirements.txt

# 3. Pokrenite Jupyter
jupyter notebook
```

**Zahtjev**: Python 3.10 ili noviji (testirano na 3.12).

---

## Redoslijed pokretanja

Notebookovi su **brojčano ovisni** – svaki sljedeći koristi podatke koje je generirao prethodni:

| # | Notebook | Što radi |
|---|---|---|
| 1 | `01_EDA_improved` | Preuzima podatke s Yahoo Finance, osnovne statistike, korelacijska analiza | 
| 2 | `02_preprocessing_improved` | ADF test stacionarnosti, ACF/PACF, train/test podjela 80/20 |
| 3 | `03_arima_improved` | Grid search reda, walk-forward predviđanje, Ljung-Box | 
| 4 | `04_holtwinters_improved` | Trening, multi-step forecast, dekompozicija, analiza reziduala | 
| 5 | `05_prophet_improved` | Trening, forecast s intervalom pouzdanosti, komponente, reziduali | 
| 6 | `06_evaluation_improved` | Usporedba sva tri modela + Naive baseline |

Svi rezultati se cache-iraju u `data/`, pa su ponovni runovi instant.

---

## Korišteni modeli

### Forecasting modeli
1. **ARIMA(p,d,q)** – AutoRegressive Integrated Moving Average  
   Optimalni red biran AIC kriterijem kroz grid search.
2. **Holt-Winters Exponential Smoothing** – aditivni trend + sezonska komponenta (period 252 dana)
3. **Prophet (Meta)** – aditivni regresijski model: trend + godišnja + tjedna sezonalnost

### Naive baseline (referentni model)
**Naive**: $\hat{y}_t = y_{t-1}$ – "sutra ≈ danas".  
Standardni referentni model u literaturi vremenskih serija – ako sofisticirani modeli ne pobjeđuju Naive, njihova kompleksnost nije opravdana.

---

## Metrike

- **MAE** – Mean Absolute Error
- **RMSE** – Root Mean Squared Error
- **MAPE** – Mean Absolute Percentage Error
- **Directionalna točnost** – postotak točno predviđenih smjerova kretanja (↑/↓)

---

## Ključni nalazi

Detaljno objašnjenje u zaključnoj sekciji notebooka 06. Sažeto:

1. **ARIMA s walk-forward predviđanjem** postiže najnižu MAE/RMSE/MAPE, jer se model re-trenira na svakom koraku.

2. **Naive baseline je iznenađujuće konkurentan** – ARIMA dobiva malu prednost, ali ne dramatičnu.

3. **Directionalna točnost** svih modela je blizu **50%** – u skladu sa slabom formom hipoteze efikasnog tržišta (Fama, 1970): cijene dionica približno slijede random walk, pa je predviđanje smjera teško po definiciji.

4. Modeli su i dalje korisni za **procjenu rizika** (Prophet daje interval pouzdanosti), **razumijevanje strukture serije** (HW dekompozicija) i **dijagnostiku** (ARIMA reziduali).

---

## Reference

- Fama, E. (1970). *Efficient Capital Markets: A Review of Theory and Empirical Work*. Journal of Finance.  
- Hyndman, R. & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3. izdanje). OTexts.  
- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5. izdanje). Wiley.

---

## Napomene

- Podaci se preuzimaju s Yahoo Finance putem `yfinance` paketa.  
  Internetska veza je potrebna prilikom prvog pokretanja notebooka `01_EDA_improved`.
- Sav generirani sadržaj (CSV-ovi, slike) sprema se u `data/` mapu.
- Walk-forward predikcije se cache-iraju kako bi se ubrzao ponovni rad.  
  Za potpuno svježe izvođenje, obrišite mapu `data/`.
