# Datos

Dos versiones de la misma base de 357 ICO (una fila por ICO). Formato: CSV separado por `;`, decimales con `,`,
UTF-8 con BOM y fechas `d/mm/aaaa`. En R: `read.csv2(ruta, sep = ";", dec = ",", check.names = FALSE)`.

| Archivo | Codificación de las variables binarias |
|---|---|
| `ico_categorica.csv` | Texto (`RENTABLE` / `NO_RENTABLE`, `PAG` / `NO_PAG`, …). La usan el árbol de decisión y el bosque aleatorio |
| `ico_dummies.csv` | 0/1. La usan el Logit y el Logit-Lasso |

## Columnas

| Columna | Descripción | `ico_dummies.csv` |
|---|---|---|
| `Nombre` | Nombre de la criptomoneda o token | — |
| `Fecha` | Fecha de cierre de la ICO (CoinDesk) | — |
| `Rentabilidad` | Outcome. *No Rentable* si `(Market Cap − Recaudo) / Recaudo − inflación acumulada de EE. UU. < 0`, con la capitalización de mercado al 6 de septiembre de 2021 | 1 = No Rentable, 0 = Rentable |
| `Duracion` | Meses entre la ICO y el corte (37 a 87) | Redondeado a meses enteros |
| `Página` | Si el proyecto tiene página web | **1 = sin página**, 0 = con página |
| `White Paper` | Si el proyecto publicó un white paper | 1 = sí, 0 = no |
| `Código` | Si el código fuente es público (p. ej. en GitHub) | 1 = sí, 0 = no |
| `Tipo de oferta` | Oferta finita o infinita de monedas | 0/1; ver la nota abajo |
| `ICO por mes` | Número de ICO en el mes de la emisión | igual |
| `VIX` | Nivel del índice de volatilidad VIX la semana anterior a la ICO | igual |
| `Variación VIX` | Variación porcentual del VIX la semana anterior | igual |
| `Precio Bitcóin` | Precio del bitcóin (US$) la semana anterior | igual |
| `Variación Bitcóin` | Variación porcentual del precio del bitcóin la semana anterior | igual |
| `Volúmen Bitcóin` | Volumen negociado de bitcóin la semana anterior | igual |
| `BG ICO`, `BG ICO Crypto`, `BG Cryptocurrency`, `BG Initial Coin Offering`, `BG Bitcoin`, `BG Ethereum` | Índice de Google Trends (0–100) de cada término la semana anterior a la ICO | igual |

**Nota sobre `Tipo de oferta`.** En `ico_categorica.csv` hay 232 ofertas infinitas y 125 finitas; en
`ico_dummies.csv` hay 235 ceros y 122 unos, y los valores no coinciden fila a fila con la versión categórica. Se
publica tal como se usó en la tesis; revisa esta columna antes de reutilizarla.

## Fuentes

- ICO y monto recaudado: registro de ICO de CoinDesk, descargado en julio de 2021 y luego despublicado
  ([copia en Internet Archive](https://web.archive.org/web/20210728083011/https://www.coindesk.com/ICO-tracker)).
- Capitalización de mercado, página web, white paper, código y tipo de oferta: CoinMarketCap (web scraping al 6 de
  septiembre de 2021). Los datos crudos no se redistribuyen.
- VIX y bitcóin: Nasdaq e Investing.
- Búsquedas: Google Trends.
