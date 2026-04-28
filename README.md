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
├── dashboard.pbix          # Dashboard Power BI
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
 Power BI                   →  Dashboard de análisis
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

## Dashboard

**Modelo estrella:** la ubicación se separó en una tabla de dimensión (`DIM_UBICACION`) siguiendo el modelo estrella, con la fact table (`FACT_PROPIEDAD`) referenciando el distrito como clave foránea.

**Métricas DAX:** se calcularon dos métricas principales usando la mediana en lugar del promedio para evitar que los outliers distorsionen los resultados — `Precio_M2_Mediana` para análisis de inversión por superficie, y `Costo_Mensual_Mediana` como costo total incluyendo mantenimiento. La relación antigüedad-precio se implementa como comparación binaria (nuevo ≤5 años / antiguo >5 años) para evaluar la rentabilidad de edificios nuevos frente a los existentes.

**Normalización de valores erróneos:** se detectaron 2 filas con valores anómalos en `banos` (212 y 25 baños respectivamente), corregidos con la mediana del dataset (2 baños) al ser errores de carga evidentes.

### Página 1 — Vista general del mercado

El objetivo de esta página es dar una primera lectura rápida del mercado y permitir exploración libre por distrito.

**Scatter: área m² vs precio en soles** — el visual central del dashboard. Permite identificar outliers (propiedades con precio inusualmente alto o bajo para su tamaño), detectar oportunidades en distritos premium con precios por debajo del cluster principal, y ver la dispersión del mercado en cada zona. Se colorea por distrito para que los clusters geográficos sean visibles de inmediato. Al clickear un punto o un distrito en la leyenda se filtran el resto de visuals de la página.

**Bar chart: precio/m² mediana por distrito** — el precio/m² es la métrica más relevante desde una perspectiva de inversión a futuro, ya que normaliza el precio por unidad de espacio y permite comparar propiedades de distintos tamaños en igualdad de condiciones. La mediana se usa en lugar del promedio por ser más robusta frente a publicaciones con precios erróneos.

**Bar charts: precio/m² mediana por dormitorios y por baños** — además de indicar qué configuración es más eficiente en precio, estos gráficos funcionan indirectamente como filtros del scatter: al seleccionar un número de dormitorios o baños el scatter se actualiza, permitiendo aislar segmentos específicos del mercado.

**Cards: costo mensual mediana y precio/m² mediana** — muestran los valores exactos del segmento filtrado en cada momento, complementando los gráficos que dan distribución pero no precisión numérica.

**Card: distrito seleccionado** — muestra el nombre del distrito activo para que el contexto del filtro sea siempre visible sin tener que leer el slicer.

**Slicer de ubicación** — permite filtrar por distrito sin necesidad de clickear el scatter, útil para usuarios que buscan una zona específica directamente.

### Página 2 — Antigüedad y eficiencia

Enfocada en la relación entre antigüedad del edificio y precio, orientada a evaluar la rentabilidad de invertir en propiedades nuevas frente a las que llevan más de 5 años de vida.

**Clustered bar: precio/m² mediana nuevo vs antiguo por distrito** — compara directamente si el premium de edificio nuevo es consistente en todas las zonas o solo en distritos premium. Usa la variable `es_nuevo` (≤5 años / >5 años) derivada en el ETL.

**Scatter: precio/m² vs antigüedad** — muestra si la relación es lineal o si existe un punto de quiebre donde la antigüedad deja de afectar el precio. Coloreado por número de dormitorios para identificar si el patrón varía por configuración.

**Tabla resumen por distrito** — matrix con mediana de precio, precio/m² y área por zona para comparación exacta de números que los gráficos no muestran con precisión.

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
- El dashboard requiere Power BI Desktop (gratuito) para abrirse

