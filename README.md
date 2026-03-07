# 📊 Merval Panel Líder — Historical Correlation Matrix

> Full historical log-return correlation analysis for all 21 stocks in Argentina's Panel Líder (MERVAL). Daily OHLC data via yfinance, visualized as a color-scaled heatmap with seaborn.

---

## 🇬🇧 English

### What it does

Downloads the **maximum available price history** for all 21 stocks in Argentina's Panel Líder and computes a **log-return correlation matrix** on daily closes. Output is a triangular heatmap showing pairwise correlations across the entire listed history of each stock.

### Tickers covered

```
ALUA  BBAR  BMA   BYMA  CEPU  COME  CRES  CVH   EDN   GGAL
LOMA  MIRG  PAMP  SUPV  TECO2 TGNO4 TGSU2 TRAN  TXAR  VALO  YPFD
```

All tickers use the `.BA` suffix (BYMA exchange via Yahoo Finance).

### Methodology

```
1. Download max history ('max', '1d') via yfinance
2. Forward-fill gaps (local holidays, suspended trading)
3. Replace non-positive prices with NaN (avoid log errors)
4. Compute daily log returns: r_t = ln(P_t / P_{t-1})
5. Drop NaN rows (aligns all series to common trading days)
6. Compute pairwise Pearson correlation matrix
7. Plot lower triangle heatmap (RdYlGn colormap, annotated)
```

### Why log returns

Log returns are used instead of simple returns because they are:
- **Time-additive:** multi-period returns sum correctly
- **Approximately normally distributed:** better for correlation estimation
- **Symmetric:** gains and losses are treated consistently

### Output

A 21×21 lower-triangular heatmap:
- **Green:** high positive correlation (stocks move together)
- **Red:** negative or low correlation (diversification potential)
- **Annotated:** exact correlation coefficient in each cell

### Use cases

- **Portfolio construction:** identify diversification opportunities within Panel Líder
- **Pairs trading:** find highly correlated pairs for mean-reversion strategies
- **Risk management:** detect hidden concentration risk in sector clusters
- **Sector analysis:** observe natural clustering (utilities, banks, energy)

### Requirements

```bash
pip install yfinance pandas numpy seaborn matplotlib
```

### Usage

```bash
jupyter notebook correlacion_merval.ipynb
# or
python correlacion_merval.py
```

### Optional export

Uncomment the last line to export the matrix to CSV:
```python
corr_matrix.to_csv('correlacion_merval_historica.csv')
```

### Skills demonstrated

- Financial data ingestion via `yfinance` (multi-ticker, max history)
- Log-return computation and alignment across heterogeneous time series
- Missing data handling: forward-fill + NaN masking for non-positive prices
- Pearson correlation matrix on equity returns
- Heatmap visualization with seaborn (masked triangular, annotated)
- Practical application: pairs trading, portfolio diversification, risk concentration

---

## 🇦🇷 Español

### Qué hace

Descarga el **máximo historial disponible** para las 21 acciones del Panel Líder argentino y calcula una **matriz de correlación de retornos logarítmicos** diarios. El output es un mapa de calor triangular con correlaciones por par sobre toda la historia cotizada de cada acción.

### Metodología

```
1. Descarga historial máximo ('max', '1d') via yfinance
2. Forward-fill de huecos (feriados locales, suspensiones)
3. Reemplaza precios no positivos con NaN (evita errores en log)
4. Calcula retornos logarítmicos diarios: r_t = ln(P_t / P_{t-1})
5. Elimina filas NaN (alinea series a días de operación comunes)
6. Calcula matriz de correlación de Pearson por pares
7. Grafica triángulo inferior (colormap RdYlGn, anotado)
```

### Por qué retornos logarítmicos

Se usan retornos logarítmicos en lugar de simples porque son:
- **Aditivos en el tiempo:** los retornos multi-período se suman correctamente
- **Aproximadamente normales:** mejor para estimación de correlaciones
- **Simétricos:** ganancias y pérdidas se tratan de forma consistente

### Casos de uso

- **Construcción de portfolios:** identificar oportunidades de diversificación dentro del Panel Líder
- **Pairs trading:** encontrar pares altamente correlacionados para estrategias de reversión a la media
- **Gestión de riesgo:** detectar concentración de riesgo sectorial oculta
- **Análisis sectorial:** observar clusters naturales (utilities, bancos, energía)

### Skills que demuestra

- Ingesta de datos financieros via `yfinance` (multi-ticker, historial máximo)
- Cálculo de retornos logarítmicos y alineación de series temporales heterogéneas
- Manejo de datos faltantes: forward-fill + enmascaramiento de precios no positivos
- Matriz de correlación de Pearson sobre retornos de acciones
- Visualización con seaborn (triángulo enmascarado, anotado)
- Aplicación práctica: pairs trading, diversificación, concentración de riesgo

---


## Author
**Galo Szlomowicz** · [github.com/GaloSzlomowicz](https://github.com/GaloSzlomowicz)

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
> *ETL utility for Argentine market data — BYMA/ROFEX CSV exports normalized to clean Excel.*

> *Historical log-return correlation matrix for Argentina's Panel Líder — full MERVAL universe, max history, daily frequency.*
