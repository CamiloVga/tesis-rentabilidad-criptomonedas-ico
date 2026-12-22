# Análisis de la rentabilidad de largo plazo de las ICO

Tesis de la **Maestría en Economía de la Universidad de los Andes** (Bogotá, 2022), de Juan Camilo Vega Barbosa.
Director: Álvaro Riascos.

- Documento final: [`tesis/analisis-rentabilidad-largo-plazo-ico.pdf`](tesis/analisis-rentabilidad-largo-plazo-ico.pdf) (40 páginas, versión posterior a la sustentación, 7 de diciembre de 2022)
- Registro en el repositorio institucional Séneca: <https://repositorio.uniandes.edu.co/entities/publication/d4d3185e-3aa5-413e-a51b-2fc9c2ed1f1a>

*English summary below.*

## Pregunta

¿Las emisiones de criptomonedas (Initial Coin Offerings, ICO) conservan en el largo plazo el valor que recaudaron?
¿Qué variables ayudan a anticipar cuáles no lo hacen? La tesis prioriza identificar bien las ICO **no rentables**,
porque el objetivo es reducir las pérdidas de los inversionistas tempranos más que señalar ganadoras.

## Datos

357 ICO emitidas entre el 21 de mayo de 2014 y el 2 de febrero de 2018, que suman más de US$1.325 millones recaudados.

- **Outcome:** una ICO es *No Rentable* si su capitalización de mercado al corte (6 de septiembre de 2021) menos lo
  recaudado, como porcentaje de lo recaudado y descontando la inflación acumulada de EE. UU., es menor que cero.
  Horizonte de 37 a 87 meses por ICO. Resultado: 218 no rentables y 139 rentables.
- **Fuentes:** registro de ICO de CoinDesk (despublicado; [copia en Internet Archive](https://web.archive.org/web/20210728083011/https://www.coindesk.com/ICO-tracker)),
  capitalización de mercado, página web, white paper, código y tipo de oferta de CoinMarketCap (web scraping),
  VIX y bitcóin de Nasdaq e Investing, y búsquedas semanales en Google Trends de seis términos.
- **16 variables explicativas:** 5 de la literatura (página web, white paper, código público, tipo de oferta, ICO por
  mes) y 11 propuestas en la tesis (nivel y variación del VIX; precio, variación y volumen del bitcóin; búsquedas de
  "ICO", "ICO Crypto", "Cryptocurrency", "Initial Coin Offering", "Bitcoin" y "Ethereum"), medidas la semana anterior
  a cada ICO.

Detalle de columnas y codificación en [`datos/README.md`](datos/README.md).

## Método

Enfoque híbrido de aprendizaje de máquinas y econometría, en R:

- Árbol de decisión (C5.0) y bosque aleatorio (Random Forest), con importancia de variables (MDA y MDG), gráficos de
  dependencia parcial y valores SHAP.
- Logit econométrico con efectos marginales.
- Logit-Lasso con validación cruzada sobre una grilla de 100 valores de λ (λ óptimo = 0,0317).

## Resultados

| Desempeño en la base de prueba | Árbol de decisión | Bosque aleatorio | Logit | Logit-Lasso |
|---|---|---|---|---|
| Exactitud | 59% | 63,3% | **74,6%** | 66,9% |
| Precisión | 68,4% | 70,6% | 85% | **92,3%** |
| Sensibilidad (No Rentables bien clasificadas) | 69,2% | 72,2% | **77%** | 68% |
| Especificidad | 43,1% | 48,1% | **67%** | 58,8% |
| F-Score | 68% | 71,4% | **81,4%** | 78,3% |

1. Las variables propuestas (búsquedas en Google y VIX) pesan más que las de la literatura en todos los modelos.
2. Más interés de los inversionistas (búsquedas en Google) y más volatilidad financiera (VIX) se asocian con ICO
   **no rentables** en el largo plazo: un posible efecto de sobrerreacción, en el que una recaudación alta pone la vara
   muy alta para la capitalización posterior.
3. El Logit tiene el mejor desempeño general; los modelos de aprendizaje de máquinas aportan otra forma de identificar
   patrones, y ambos enfoques se complementan.

Limitaciones que la propia tesis señala: censura por la derecha (cada ICO tiene un horizonte distinto hasta el corte)
y una muestra pequeña.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `tesis/` | Documento final en PDF |
| `codigo/tesis.Rmd` | Fuente en R Markdown que genera el documento: datos, modelos, tablas y figuras |
| `codigo/exploratorio/analisis-exploratorio.Rmd` | Borrador anterior (junio de 2022) con pruebas de supervivencia, XGBoost y KNN |
| `datos/` | Bases finales de 357 ICO usadas en los modelos y su diccionario |
| `modelos/` | Árboles de decisión entrenados (`.RData`) que carga `tesis.Rmd` |

## Cómo reproducir

1. Instalar R y los paquetes que carga `codigo/tesis.Rmd`: `AER`, `C50`, `caret`, `DALEX`, `data.table`, `dplyr`,
   `expss`, `ggplot2`, `glmnet`, `gmodels`, `kableExtra`, `knitr`, `lubridate`, `pdp`, `psych`, `randomForest`,
   `shapr`, `survival`, `survminer`, `tidyverse`, `vip`, `xgboost`, `xtable` y `csvread`.
2. Abrir `codigo/tesis.Rmd` con `codigo/` como directorio de trabajo y compilarlo (*Knit*). La semilla es
   `set.seed(821)`.

**Archivos pendientes** para compilar el documento completo; no estaban en el material original y se agregarán si
aparecen: `references.bib` (bibliografía), `Diagrama Partición.PNG` (Figura 1) y `renta.csv` (histograma de la
Figura 2). El borrador exploratorio además lee `Knn_bas_tes.csv`.

Los únicos cambios al código original son las rutas de lectura, para que apunten a `datos/` y `modelos/`.

## Problemas conocidos de los datos

- En `datos/ico_dummies.csv`, la columna `Tipo de oferta` no coincide fila a fila con la de `datos/ico_categorica.csv`
  (122 ofertas codificadas como 1, frente a 232 infinitas y 125 finitas en la base categórica). Se publica tal como se
  usó en la tesis; conviene revisarla antes de reutilizarla.
- En `datos/ico_dummies.csv`, `Página` vale 1 cuando la ICO **no** tiene página web (ver el diccionario).

## Citar

> Vega Barbosa, J. C. (2022). *Análisis de la rentabilidad de largo plazo de las ICO* [Tesis de maestría,
> Universidad de los Andes]. Repositorio institucional Séneca.

También en [`CITATION.cff`](CITATION.cff).

## Uso

El autor conserva los derechos sobre el documento y el código; para reutilizarlos, pide permiso al autor. Los datos
derivan de fuentes de terceros (CoinDesk, CoinMarketCap, Google Trends, Nasdaq, Investing) y quedan sujetos a sus
términos; por eso el repositorio incluye solo las bases finales procesadas y no los datos crudos extraídos por
web scraping.

---

## English summary

**Long-term profitability of Initial Coin Offerings (ICOs).** Master's thesis in Economics, Universidad de los Andes
(Bogotá, 2022). Using 357 ICOs issued between 2014 and 2018, the thesis classifies each one as profitable or not by
September 2021 (market cap versus amount raised, adjusted for US inflation) and compares a decision tree (C5.0),
random forest, an econometric logit and a logit-lasso, with variable importance (MDA, MDG), partial dependence plots
and SHAP values. Google search interest in ICO-related terms and the VIX volatility index are the strongest
predictors, and both are associated with **unprofitable** ICOs. The logit performs best (74.6% accuracy, 77%
sensitivity on unprofitable ICOs, 81.4% F-score). Code is R Markdown (`codigo/tesis.Rmd`); processed data are in
`datos/`.
