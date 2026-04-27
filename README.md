# Análisis del Mercado de Alquiler de Departamentos en Lima

Análisis de precios y características del mercado inmobiliario de alquiler en Lima, Perú.
Los datos fueron recolectados directamente desde Properati mediante web scraping y procesados con un pipeline ETL completo.

## Demo

> *WIP*

## Estructura del proyecto

```
├── Data_Scr.ipynb          # Scraper — recolección de datos desde Properati
├── ETL.ipynb               # Pipeline de limpieza y transformación
├── properati_lima.csv      # Dataset crudo — tanda 1 (gitignored)
├── properati_lima_2.csv    # Dataset crudo — tanda 2 (gitignored)
├── properati_lima_clean.csv # Dataset final limpio (gitignored)
├── dashboard.pbix          # Dashboard Power BI (WIP)
├── assets/ (WIP)
│   └── demo.gif            # Grabación del dashboard
└── README.md
```

## Pipeline

```
Properati (web)
      ↓
 Selenium + BeautifulSoup   →  properati_lima*.csv   (datos crudos)
      ↓
 ETL (pandas / numpy)       →  properati_lima_clean.csv
      ↓
 Power BI                   →  Dashboard de análisis (WIP)
```

## Dataset

**Fuente:** [Properati Perú](https://www.properati.com.pe) — Departamentos en alquiler, Lima  
**Registros:** ~1,750 propiedades  
**Fecha de extracción:** Abril 2026

### Campos del dataset limpio

| Campo | Tipo | Descripción |
|---|---|---|
| `ubicacion` | str | Distrito |
| `precio_num` | float | Precio original en moneda de publicación |
| `moneda` | str | USD o PEN |
| `precio_soles` | float | Precio convertido a soles (TC: S/.3.47) |
| `mantenimiento_soles` | float | Cuota de mantenimiento en soles |
| `dormitorios` | int | Número de dormitorios |
| `banos` | int | Número de baños |
| `area_m2` | int | Superficie en m² |
| `precio_m2` | float | Precio por m² en soles |
| `ano_construccion` | int | Año de construcción |
| `antiguedad` | int | Años desde construcción (2025 - año) |
| `tipo_propiedad` | str | Apartamento, Casa, etc. |
| `descripcion` | str | Primeros 500 caracteres del anuncio |

## Decisiones del ETL

**Variables eliminadas:** `precio_raw`, `titulo`, `tipo_operacion` — redundantes o sin valor analítico.

**Filas eliminadas:** propiedades sin `dormitorios`, `banos` o `area_m2` — variables centrales del análisis.

**Normalización de año y mantenimiento:** mediana por distrito (luego global) en lugar de eliminar,
para conservar registros válidos en otras dimensiones.

**Outliers:** filtro por percentiles 1–99 en `precio_soles` y `area_m2`.

## Setup

**Requisitos:** Python 3.11+, Google Chrome

```bash
git clone https://github.com/Gyths/Data-Vivienda.git
cd Data-Vivienda
pip install -r requirements.txt
```

Ejecutar:
1. `Data_Scr.ipynb` — genera los CSVs crudos
2. `ETL.ipynb` — genera `properati_lima_clean.csv`
3. Abrir `dashboard.pbix` en Power BI Desktop

## Roadmap

- [ ] Modelo de predicción de precio (regresión)
- [ ] Extracción de features desde descripción (amoblado, cochera, vista)
- [ ] Ampliar a portal Infocasas y Adondevivir para comparación

## Notas

- El tipo de cambio USD/PEN usado es S/.3.47 (Abril 2026)
- El dashboard requiere Power BI Desktop (gratuito) para abrirse (WIP)

