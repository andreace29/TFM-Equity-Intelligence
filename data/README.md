# Datos — Equity Intelligence

Esta carpeta contiene los datos financieros utilizados en el proyecto Equity Intelligence, desde su adquisición en SEC EDGAR hasta la generación de la capa Silver. Su finalidad es documentar el origen, la organización, el significado y el procedimiento de reproducción de los datos.

La memoria de la actividad, el diagnóstico de calidad y las decisiones de limpieza se desarrollan en [Actividad 1 — Python](../docs/entregas/01_python.md).

## 1. Fuente de datos y cobertura

La fuente utilizada es **SEC EDGAR — Company Facts API**, proporcionada por la U.S. Securities and Exchange Commission (SEC). Se obtienen observaciones financieras en formato JSON, etiquetadas mediante la taxonomía US GAAP y expresadas en dólares estadounidenses (USD).

| Empresa | Ticker | CIK | Archivo original |
|---|---|---|---|
| Microsoft | MSFT | `0000789019` | `MSFT.json` |
| NVIDIA | NVDA | `0001045810` | `NVDA.json` |
| Advanced Micro Devices | AMD | `0000002488` | `AMD.json` |
| Intel | INTC | `0000050863` | `INTC.json` |

**Endpoint de adquisición:** `https://data.sec.gov/api/xbrl/companyfacts/CIK{CIK}.json`, sustituyendo `{CIK}` por el identificador de diez dígitos de cada empresa.

- [Documentación oficial de la API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)
- [Normas de acceso a EDGAR](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data)

La muestra utilizada en la actividad contiene 9.307 observaciones, 24 etiquetas contables y cierres comprendidos entre el 30/12/2006 y el 30/09/2026. Los metadatos de adquisición permiten identificar los archivos locales utilizados. El análisis de cobertura se ha centrado en el intervalo 01/10/2016–30/09/2026, con 161 cierres empresa-periodo observados, pero Silver conserva el histórico completo extraído.

Las empresas presentan información periódica mediante informes anuales y trimestrales, además de comunicaciones complementarias. La API incorpora las nuevas publicaciones y puede incluir información comparativa de ejercicios anteriores. Por ello, la fecha de cierre (`end`) no debe confundirse con la fecha de presentación (`filed`).

## 2. Organización de la carpeta

La siguiente estructura representa los archivos disponibles localmente después de ejecutar los notebooks:

```text
data/
├── raw/
│   ├── .gitkeep
│   ├── AMD.json
│   ├── INTC.json
│   ├── MSFT.json
│   └── NVDA.json
├── interim/
│   ├── financial_facts.csv
│   └── metadata_adquisicion.csv
├── silver/
│   ├── .gitkeep
│   └── financial_facts_silver.csv
└── README.md
```

| Capa | Archivo | Contenido |
|---|---|---|
| RAW | `raw/{ticker}.json` | Respuesta original de la API por empresa, sin transformar. |
| Interim | `interim/financial_facts.csv` | Extracción en formato tabular de las 24 etiquetas seleccionadas: 9.307 filas y 13 columnas. |
| Interim | `interim/metadata_adquisicion.csv` | Metadatos de los archivos utilizados en la adquisición. |
| Silver | `silver/financial_facts_silver.csv` | Datos normalizados, clasificados y validados: 9.307 filas y 18 columnas. |

Los archivos `.gitkeep` permiten conservar las carpetas correspondientes en Git cuando están vacías. La estructura local no implica que todos los archivos de datos estén versionados en GitHub.

## 3. Obtención y reproducción de los datos

### Requisitos previos

- Disponer del repositorio Git clonado, Python y un entorno virtual con las dependencias del proyecto (principalmente `pandas`, `numpy`, `requests`, `matplotlib`, `seaborn` y soporte para notebooks de Jupyter).
- Seleccionar ese entorno como kernel de los notebooks en Visual Studio Code.
- Disponer de conexión a Internet para las peticiones a SEC EDGAR y configurar un `User-Agent` identificativo con un contacto válido, sin publicar direcciones personales innecesarias.

### Orden de ejecución

| Paso | Notebook | Resultado |
|---:|---|---|
| 1 | [01_descarga_datos.ipynb](../notebooks/01_python/01_descarga_datos.ipynb) | Descarga o reutilización de los JSON originales, extracción del CSV Interim y generación de metadatos. |
| 2 | [02_eda.ipynb](../notebooks/01_python/02_eda.ipynb) | Diagnóstico de calidad, cobertura y compatibilidad contable. |
| 3 | [03_limpieza_datos.ipynb](../notebooks/01_python/03_limpieza_datos.ipynb) | Normalización, validaciones y exportación del CSV Silver. |

Ejecutar cada notebook desde el principio mediante **Run All**, sin depender de variables de sesiones anteriores. Las rutas se localizan a partir de la raíz del repositorio Git, evitando rutas absolutas propias de un ordenador.

Si los JSON originales no están disponibles, el primer notebook permite descargarlos desde la API. Si están disponibles, deben conservarse sin sobrescribir para reproducir la muestra de referencia. Para regenerar Silver a partir del CSV Interim ya validado, basta con ejecutar el tercer notebook; no es necesario repetir el EDA.

> **Reproducibilidad histórica:** Company Facts es una fuente dinámica. Una nueva descarga puede incorporar nuevas observaciones o modificaciones y no producir exactamente las 9.307 filas de la muestra original. Para reproducir las cifras de la actividad deben utilizarse los mismos archivos RAW o el mismo CSV Interim. Algunos controles están fijados a las dimensiones y resultados de esta muestra; deberán revisarse al actualizarla.

## 4. Granularidad y diccionario de datos

Cada fila representa una observación de una partida contable de una empresa, para una fecha o intervalo determinado y publicada en un informe concreto. No equivale a una fila por empresa y trimestre.

La combinación `ticker`, `concept`, `unit`, `start` y `end` identifica un grupo de observaciones contables. Los campos `accn` y `filed` permiten distinguir y rastrear las publicaciones de esas observaciones. Se conservan las versiones con importes diferentes y las repeticiones entre informes.

### Variables originales (RAW → Interim → Silver)

| Variable | Tipo en Silver (Python) | Descripción |
|---|---|---|
| `end` | datetime | Fecha de cierre de la observación. |
| `val` | int64 | Importe financiero en USD, sin escalado. |
| `accn` | string | Identificador del informe presentado ante la SEC. |
| `fy` | Int64, nullable | Ejercicio fiscal asociado al informe. |
| `fp` | string | Periodo fiscal del informe (`Q1`, `Q2`, `Q3`, `FY`, etc.). |
| `form` | string | Tipo de informe (10-K, 10-Q, 10-Q/A, 8-K o DEF 14A). |
| `filed` | datetime | Fecha de presentación del informe. |
| `concept` | string | Etiqueta contable original US GAAP. |
| `ticker` | string | Símbolo bursátil de la empresa. |
| `cik` | string | Identificador SEC de diez dígitos, conservando ceros iniciales. |
| `unit` | string | Unidad de medida; USD en esta muestra. |
| `frame` | string, nullable | Referencia temporal opcional de SEC EDGAR. |
| `start` | datetime, nullable | Fecha inicial del periodo; ausente en variables de stock. |

`fp` también admite nulos. Los campos `fy` y `fp` describen el informe y no necesariamente el periodo económico original de cada dato comparativo. Para determinar este último se deben utilizar las fechas de la observación y el contexto del informe.

### Variables incorporadas en Silver

| Variable | Tipo en Silver (Python) | Descripción |
|---|---|---|
| `tipo_informe` | Texto | Principal (10-K, 10-Q y modificaciones) o Complementario (8-K, DEF 14A). |
| `tipo_variable` | Texto | Stock (magnitud en una fecha) o Flujo (magnitud durante un intervalo). |
| `duracion_dias` | Int64, nullable | Diferencia entre `end` y `start`, incluyendo ambos días. Nula en stock. |
| `tipo_periodo` | Texto | Stock, Trimestral, Semestral, Nueve meses o Anual, según la duración. |
| `retraso_publicacion_dias` | int64 | Días transcurridos entre `end` y `filed`. |

Los CSV utilizan codificación UTF-8, separador coma y fechas `YYYY-MM-DD`. En Silver los campos nulos se representan mediante campos vacíos. El formato CSV no conserva los tipos de datos: deberán declararse explícitamente durante la importación a SQL, especialmente los identificadores, las fechas y los enteros que admiten nulos.

## 5. Capa Silver y controles de calidad

El archivo de salida es `data/silver/financial_facts_silver.csv`. Su tamaño observado es de 1,38 MB.

| Indicador | Interim | Silver |
|---|---:|---:|
| Registros | 9.307 | 9.307 |
| Columnas | 13 | 18 |
| Empresas | 4 | 4 |
| Etiquetas contables | 24 | 24 |
| Duplicados exactos | 0 | 0 |
| Nulos en las columnas originales | 11.687 | 11.687 |
| Grupos con diferentes importes | 146 | 146 |

Se han conservado todos los registros y los importes originales. Se han verificado los identificadores, los campos obligatorios, la coherencia de las fechas, los signos de determinadas partidas y la coincidencia entre los dos totales publicados del balance en 314 comparaciones. También se ha leído nuevamente el CSV exportado para comprobar su igualdad con el DataFrame validado tras recuperar los tipos correspondientes.

## 6. Condiciones de uso, privacidad y publicación

La SEC indica que los contenidos públicos de los informes EDGAR pueden consultarse y reutilizarse gratuitamente. El uso académico, la transformación y la distribución de los datos financieros públicos seleccionados son compatibles con esta política, respetando las condiciones de acceso y revisando el contenido antes de su publicación. Se documenta la procedencia de los datos; no se atribuye al proyecto una licencia general sobre todo el contenido de terceros.

La SEC limita el acceso automatizado a un máximo de 10 peticiones por segundo y solicita identificar el cliente mediante el encabezado `User-Agent`. La adquisición del proyecto utiliza peticiones espaciadas y evita descargar nuevamente los archivos existentes cuando procede.

Los campos extraídos corresponden a información financiera pública de empresas; no se han seleccionado identificadores de personas ni datos personales como variables analíticas. Deben revisarse los archivos y las salidas de los notebooks antes de compartirlos, excluyendo credenciales, correos personales y configuraciones privadas.

Como criterio de organización, se recomienda conservar los JSON originales localmente, publicar el código y las instrucciones de generación, y compartir únicamente las muestras o los CSV revisados que resulte necesario distribuir. La política final de archivos versionados deberá reflejarse en el `.gitignore` del repositorio. Debe garantizarse que el profesorado pueda acceder a la muestra original o a una vía equivalente de revisión acordada.

Referencia: [Preguntas frecuentes de la SEC sobre acceso y reutilización](https://www.sec.gov/about/webmaster-frequently-asked-questions).

## 7. Limitaciones y continuidad hacia Gold

- Intel presenta 13 cierres sin información de efectivo ordinario en el intervalo analizado. El efectivo restringido no se utiliza como sustituto automático.
- AMD e Intel carecen de pasivo total directo bajo la etiqueta seleccionada; su reconstrucción requiere validación contable.
- Las fórmulas candidatas para la deuda financiera total tienen una cobertura potencial del 57,76 % de los cierres observados; la disponibilidad no garantiza equivalencia contable.
- Los ingresos y el beneficio operativo alcanzan una cobertura trimestral potencial del 100 % mediante la combinación de datos directos y posibles reconstrucciones de Q4, pendiente de validar importes y versiones.
- La fecha `filed` se conserva como referencia de disponibilidad en la fuente para reducir el riesgo de *data leakage*. Las fechas de presentación no garantizan la primera publicación pública ni su hora exacta.

La capa Silver conserva el detalle necesario para la siguiente actividad. La homogeneización de etiquetas, la integración de partidas, la reconstrucción trimestral y el cálculo de ratios financieros y del margen operativo TTM se realizarán en Gold, previa validación de su compatibilidad.
