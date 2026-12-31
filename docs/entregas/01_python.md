# Actividad 1. Python: fuentes de datos, EDA y limpieza

**Equity Intelligence — estudio de viabilidad y generación de la capa Silver**

> **Resultado:** 9.307 observaciones financieras, 18 columnas, cuatro empresas y 24 etiquetas contables. Se ha conservado el 100 % de los registros y se ha verificado la integridad del CSV resultante.

## Índice

1. [Idea seleccionada y objetivo](#1-idea-seleccionada-y-objetivo)
2. [Datos necesarios y finalidad](#2-datos-necesarios-y-finalidad)
3. [Fuentes de datos y adquisición](#3-fuentes-de-datos-y-adquisición)
4. [EDA: análisis exploratorio de datos](#4-eda-análisis-exploratorio-de-datos)
5. [Pipeline de limpieza con Python](#5-pipeline-de-limpieza-con-python)
6. [Resultados de la limpieza](#6-resultados-de-la-limpieza)
7. [Conclusiones y viabilidad](#7-conclusiones-y-viabilidad)
8. [Reproducibilidad y documentación](#8-reproducibilidad-y-documentación)

---

## 1. Idea seleccionada y objetivo

### 1.1. Descripción del proyecto

**Equity Intelligence: análisis financiero y evaluación de oportunidades de inversión mediante Machine Learning** es un proyecto orientado al análisis fundamental de empresas tecnológicas estadounidenses cotizadas en bolsa.

El objetivo es desarrollar una herramienta que permita evaluar la situación económica y financiera de distintas compañías a partir de sus estados financieros históricos, proporcionando información objetiva que facilite la comprensión de su salud financiera y la identificación de posibles oportunidades de inversión.

Se trabajará principalmente con cuatro dimensiones financieras:

- **Posición de caja:** efectivo y equivalentes disponibles para hacer frente a las necesidades de la empresa.
- **Endeudamiento:** nivel de deuda de la compañía y su relación con otros elementos de su estructura financiera.
- **Solvencia:** capacidad de la empresa para respaldar sus obligaciones financieras a largo plazo.
- **Liquidez:** capacidad para afrontar los compromisos financieros a corto plazo.

Adicionalmente, se estudiará la evolución del margen operativo TTM (*Trailing Twelve Months*) con el objetivo de desarrollar posteriormente modelos de Machine Learning capaces de estimar su valor a cuatro trimestres vista.

La propuesta original contemplaba un universo inicial de entre ocho y doce compañías. Para esta prueba de viabilidad se ha acotado la muestra a Microsoft, NVIDIA, AMD e Intel, manteniendo el objetivo del proyecto y dejando la ampliación para fases posteriores. El producto mínimo viable se centra en el análisis fundamental; el análisis técnico bursátil queda fuera de esta entrega.

El futuro modelo predictivo se contrastará inicialmente mediante una regresión Ridge frente a una referencia de persistencia del último margen conocido. En esta actividad no se entrenan modelos ni se calculan indicadores definitivos.

### 1.2. Objetivo de esta actividad

En esta actividad se ha comprobado la viabilidad de obtener y utilizar información financiera de empresas tecnológicas estadounidenses.

Para ello, se ha utilizado como fuente principal SEC EDGAR, el sistema oficial de consulta de información financiera de la Comisión de Bolsa y Valores de Estados Unidos (SEC).

Se ha realizado una extracción de datos, un análisis exploratorio (EDA) y un proceso de limpieza reproducible utilizando Python.

El resultado es una primera muestra de datos financieros preparada (capa Silver), que servirá como punto de partida para las siguientes fases del proyecto.

---

## 2. Datos necesarios y finalidad

### 2.1. Información necesaria y relación con el producto

Para construir los indicadores descriptivos y predictivos necesitamos partidas del balance y de la cuenta de resultados, así como información que permita determinar cuándo estuvo disponible cada observación.

| Información necesaria | Etiquetas o campos principales | Uso previsto |
|---|---|---|
| Posición de caja | `CashAndCashEquivalentsAtCarryingValue` | Evaluación del efectivo y equivalentes disponibles |
| Liquidez | `AssetsCurrent`, `LiabilitiesCurrent` | Relación entre activos y obligaciones corrientes |
| Solvencia | `Assets`, `Liabilities` y componentes patrimoniales | Evaluar la capacidad de los activos para respaldar las obligaciones |
| Endeudamiento | `DebtCurrent`, `LongTermDebt`, `LongTermDebtCurrent`, `LongTermDebtNoncurrent`, entre otras | Construir una medida de deuda financiera sin doble contabilización |
| Ingresos | `Revenues`, `SalesRevenueNet`, `RevenueFromContractWithCustomerExcludingAssessedTax` | Denominador del margen operativo y evolución de ventas |
| Beneficio operativo | `OperatingIncomeLoss` | Numerador del margen operativo TTM |
| Beneficio neto y patrimonio | `NetIncomeLoss`, `StockholdersEquity` y etiquetas complementarias | Contextualizar resultados y estructura financiera |
| Identificación y disponibilidad | `ticker`, `cik`, `accn`, `start`, `end`, `filed`, `form` | Asegurar la trazabilidad y la selección temporal de las observaciones |

El margen operativo TTM se calculará en Gold dividiendo la suma del beneficio operativo de cuatro trimestres consecutivos entre la suma de sus ingresos, siempre que los periodos y las definiciones contables sean compatibles. El objetivo predictivo será su valor cuatro trimestres después.

### 2.2. Datos obtenidos y datos pendientes

Se dispone de una primera muestra de todas estas familias de datos, pero no de todos sus componentes de forma completa y directamente comparable. Las ausencias de efectivo de Intel, pasivo total de AMD e Intel y la cobertura irregular de la deuda requieren trabajo adicional. No se consideran datos obtenidos las reconstrucciones que todavía no se han validado.

### 2.3. Variables de identificación y contexto

| Campo | Descripción |
|---|---|
| `ticker`, `cik` | Símbolo bursátil e identificador SEC de la empresa |
| `concept`, `val`, `unit` | Etiqueta US GAAP, importe entero y unidad monetaria (USD) |
| `start`, `end` | Inicio, si procede, y cierre del periodo económico |
| `filed`, `accn`, `form` | Fecha de presentación, identificador y tipo de informe |
| `fy`, `fp` | Ejercicio y periodo fiscal del informe; no necesariamente de cada dato histórico |
| `frame` | Referencia temporal complementaria de SEC EDGAR |

El nombre de la empresa está disponible en los JSON originales; la tabla de observaciones identifica a las compañías mediante `ticker` y `cik`. No se han utilizado cotizaciones bursátiles ni datos personales de inversores.

---

## 3. Fuentes de datos y adquisición

### 3.1. Ficha de la fuente: SEC EDGAR

#### Origen y acceso

| Campo | Descripción |
|---|---|
| Proveedor | U.S. Securities and Exchange Commission (SEC) |
| Sistema | EDGAR — Electronic Data Gathering, Analysis, and Retrieval |
| Fuente | Company Facts API |
| Documentación | [EDGAR Application Programming Interfaces](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) |
| Método de obtención | Peticiones HTTP GET mediante Python y `requests` |
| Formato de origen | JSON, información XBRL estructurada |
| Taxonomía seleccionada | `us-gaap` |
| Unidad seleccionada | USD |
| Autenticación | La API pública de consulta no requiere cuenta ni clave API |
| Fecha de adquisición | 08/12/2026, según la ejecución original y las fechas de modificación UTC de los cuatro JSON registradas en `data/interim/metadata_adquisicion.csv` |

La consulta se realiza por CIK de diez dígitos, incluidos sus ceros iniciales:

```text
https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json
```

| Empresa | Ticker | CIK | Acceso directo |
|---|---|---|---|
| Microsoft | MSFT | `0000789019` | [JSON](https://data.sec.gov/api/xbrl/companyfacts/CIK0000789019.json) |
| NVIDIA | NVDA | `0001045810` | [JSON](https://data.sec.gov/api/xbrl/companyfacts/CIK0001045810.json) |
| AMD | AMD | `0000002488` | [JSON](https://data.sec.gov/api/xbrl/companyfacts/CIK0000002488.json) |
| Intel | INTC | `0000050863` | [JSON](https://data.sec.gov/api/xbrl/companyfacts/CIK0000050863.json) |

#### Condiciones de uso y privacidad

La SEC indica expresamente en sus [preguntas frecuentes sobre reutilización](https://www.sec.gov/about/webmaster-frequently-asked-questions) que el contenido público de los informes EDGAR y el creado por el gobierno puede consultarse y reutilizarse libremente. Esta autorización respalda la extracción de las partidas financieras públicas, su transformación y la publicación de muestras derivadas para el proyecto académico, con atribución a SEC EDGAR. No se atribuye a la fuente una licencia Creative Commons o MIT que no haya sido identificada, ni se extiende esta conclusión a materiales de terceros sujetos a restricciones específicas.

El acceso automatizado debe respetar las [instrucciones de acceso a EDGAR](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data), los [recursos para desarrolladores](https://www.sec.gov/about/developer-resources) y la [política de privacidad y seguridad de la SEC](https://www.sec.gov/privacy.htm). Se requiere identificar las peticiones mediante un `User-Agent` con un contacto válido y respetar el máximo de diez peticiones por segundo. El procedimiento de descarga secuencial incorpora una pausa de un segundo entre nuevas descargas.

La muestra tabular seleccionada contiene importes contables corporativos, fechas e identificadores de entidades e informes públicos, no registros de clientes ni historiales individuales. No se necesitan datos personales para el análisis. El correo de contacto utilizado en las peticiones debe mantenerse fuera del código publicado y configurarse localmente. Antes de publicar el repositorio se revisarán también las salidas de los notebooks, metadatos y archivos originales para excluir datos personales innecesarios, credenciales y rutas privadas.

El código, la documentación y las muestras tabulares revisadas pueden compartirse con el equipo y el profesorado y publicarse en el repositorio conforme a las condiciones indicadas. Los JSON originales solo se versionarán tras revisar su contenido. Si se conservan fuera de GitHub, deberá facilitarse al profesorado y al equipo una vía de acceso a la misma instantánea. La configuración de versionado y la revisión de privacidad deben verificarse antes de la entrega. La consulta de las condiciones oficiales se ha realizado el 09/12/2026.

#### Frecuencia, cobertura y granularidad

Los informes 10-K se generan por ejercicio fiscal y los 10-Q normalmente cubren los tres primeros trimestres. Los 8-K responden a acontecimientos o comunicaciones específicas. Según la documentación de la SEC, la API se actualiza conforme se difunden los informes, con un retraso técnico normalmente inferior a un minuto para los datos XBRL; esto no equivale al retraso entre cierre económico y presentación del informe.

La muestra abarca cuatro empresas estadounidenses y cierres entre el 30/12/2006 y el 30/09/2026. Para el análisis de viabilidad se utiliza una ventana de aproximadamente diez años (01/10/2016–30/09/2026). Los resultados no son extrapolables automáticamente al conjunto del mercado ni a otros sectores o marcos contables.

Cada fila representa una partida financiera de una empresa y un periodo, expresada en USD y publicada en un informe determinado. Una misma partida puede aparecer varias veces en distintos informes. Los campos `ticker`, `concept`, `unit`, `start` y `end` identifican el grupo de observaciones económicas; `accn` y `filed` permiten distinguir su procedencia y disponibilidad. La fecha `start` es estructuralmente nula para variables de stock. `fy` y `fp` describen el contexto fiscal del informe y no necesariamente el periodo económico original de cada partida histórica.

No se han integrado fuentes externas en esta actividad. Aunque todas las empresas utilizan US GAAP y USD, las diferencias de calendario, etiquetado y alcance contable deben validarse antes de realizar comparaciones.

La API Submissions se identificó inicialmente como recurso complementario para consultar el historial de informes, pero la muestra de esta actividad se ha extraído de Company Facts. No se ha incorporado una segunda fuente de datos.

### 3.2. Adquisición automatizada de los datos

El notebook [01_descarga_datos.ipynb](../../notebooks/01_python/01_descarga_datos.ipynb) automatiza la obtención de los JSON, comprueba los CIK de las respuestas y conserva los archivos originales en `data/raw/`. La extracción selecciona las etiquetas de interés en la taxonomía US GAAP y en USD, sin eliminar las publicaciones históricas repetidas.

| Característica | Extracción inicial | Extracción ampliada |
|---|---:|---:|
| Empresas | 4 | 4 |
| Etiquetas contables | 13 | 24 |
| Registros | 7.334 | 9.307 |
| Columnas | 13 | 13 |

Se incorporaron once etiquetas adicionales para estudiar alternativas de ingresos, deuda y patrimonio. La ampliación añadió 1.973 registros sin modificar los registros iniciales, según la comparación realizada en el notebook.

| Empresa | Registros extraídos |
|---|---:|
| Microsoft | 2.706 |
| NVIDIA | 2.202 |
| AMD | 2.106 |
| Intel | 2.293 |
| **Total** | **9.307** |

La adquisición genera `data/interim/financial_facts.csv` y `data/interim/metadata_adquisicion.csv`. Los cuatro archivos RAW ocupan aproximadamente 17,12 MB. Se ha comprobado que el CSV intermedio conserva los datos extraídos.

El notebook conserva las respuestas JSON originales y evita sobrescribir los archivos RAW existentes. La descarga de las empresas adicionales comprueba el estado HTTP y el CIK, e incorpora un tiempo de espera entre peticiones. La extracción se realiza a partir de los JSON locales. Los metadatos incluyen URL, nombre de archivo, fecha de modificación UTC, tamaño en bytes y huella SHA-256. Esta huella permite identificar la instantánea, aunque la fecha de modificación no constituye una prueba independiente del instante de descarga.

| Archivo RAW | Fecha de modificación (UTC) | Tamaño (bytes) |
|---|---|---:|
| `MSFT.json` | 08/12/2026 17:27:16 | 4.938.072 |
| `NVDA.json` | 08/12/2026 17:41:40 | 4.092.966 |
| `AMD.json` | 08/12/2026 17:41:42 | 3.733.700 |
| `INTC.json` | 08/12/2026 17:41:45 | 4.363.467 |

La adquisición y la extracción ampliada han sido comprobadas mediante las comparaciones de integridad del notebook. No se han aplicado todavía reconstrucciones financieras ni agregaciones trimestrales.

---

## 4. EDA: análisis exploratorio de datos

El análisis exploratorio de datos tiene como objetivo estudiar la estructura, calidad, distribución, cobertura temporal y compatibilidad contable de la información financiera obtenida mediante la API Company Facts de SEC EDGAR.

Los resultados de este análisis permitirán identificar los principales problemas del conjunto de datos y justificar las transformaciones que se aplicarán posteriormente durante la construcción de la capa Silver.

El código, los resultados detallados y las visualizaciones del análisis se encuentran disponibles en el notebook [`02_eda.ipynb`](../../notebooks/01_python/02_eda.ipynb).

### 4.1. Carga e inspección inicial

Como primera aproximación se exploró la partida `Assets` de Microsoft. Posteriormente, se amplió el análisis al conjunto de las cuatro empresas. Los resultados siguientes corresponden al conjunto ampliado de 24 etiquetas.

El análisis se ha realizado sobre el archivo `data/interim/financial_facts.csv`, generado durante la fase de adquisición.

| Característica | Resultado |
|---|---:|
| Empresas analizadas | Microsoft, NVIDIA, AMD e Intel |
| Registros financieros | 9.307 |
| Columnas originales | 13 |
| Etiquetas contables | 24 |
| Informes diferentes | 280 |
| Fechas de cierre diferentes | 229 |
| Unidad monetaria | USD |
| Primer cierre contable | 30/12/2006 |
| Último cierre contable | 30/09/2026 |

Cada registro representa una observación financiera asociada a una empresa, una etiqueta contable, un periodo económico y un informe financiero concreto.

Durante el EDA no se han modificado los archivos originales. Las transformaciones realizadas tienen carácter exploratorio y servirán para justificar el posterior pipeline de limpieza.

### 4.2. Análisis de calidad

La inspección inicial ha mostrado una estructura adecuada, aunque determinadas variables requieren una normalización de sus tipos de datos.

Las fechas start, end y filed deberán convertirse al formato datetime, mientras que fy deberá convertirse a un entero que admita valores nulos (Int64). Los identificadores cik y accn se conservarán como texto y los importes financieros mantendrán su unidad monetaria original.

**Valores ausentes**

| Variable | Valores ausentes | Porcentaje |
|---|---:|---:|
| start | 5.857 | 62,93 % |
| frame | 5.626 | 60,45 % |
| fy | 102 | 1,10 % |
| fp | 102 | 1,10 % |
| Resto de variables | 0 | 0,00 % |

El análisis ha permitido comprobar que:
- Los valores ausentes de start corresponden exclusivamente a variables de stock y constituyen nulos estructurales.
- La ausencia de frame no impide identificar los periodos mediante las fechas disponibles.
- Los valores ausentes de fy y fp se concentran exclusivamente en los informes 8-K y DEF 14A.
- Las nueve columnas restantes no presentan valores ausentes.
Por tanto, no se considera necesario realizar imputaciones ni eliminar registros por la presencia de estos valores nulos.

**Controles generales de calidad**

| Control realizado | Incidencias detectadas |
|---|---:|
| Duplicados exactos | 0 |
| Fechas inválidas | 0 |
| Fecha de inicio posterior al cierre | 0 |
| Fecha de presentación anterior al cierre | 0 |
| Importes negativos en partidas sometidas al control de saldos no negativos | 0 |
| Diferencias entre los totales publicados `Assets` y `LiabilitiesAndStockholdersEquity` | 0 de 314 comparaciones |

Los resultados muestran una elevada consistencia estructural y temporal de los datos, aunque esto no garantiza por sí solo la equivalencia de todas las etiquetas contables.

### 4.3. Duplicados y versiones contables

Aunque no se han detectado duplicados exactos, una misma observación financiera puede aparecer en diferentes informes.

Agrupando los registros por empresa, concepto, unidad monetaria y fechas de inicio y cierre, se han identificado 4.156 grupos contables.

| Tipo de observación | Grupos | Porcentaje |
|---|---:|---:|
| Observación única | 1.954 | 47,02 % |
| Repeticiones con el mismo importe | 2.056 | 49,47 % |
| Posibles reformulaciones | 146 | 3,51 % |
| **Total** | **4.156** | **100 %** |

Las diferencias entre importes publicados afectan a las cuatro empresas:

| Empresa | Grupos afectados | Porcentaje sobre sus grupos |
|---|---:|---:|
| NVIDIA | 44 | 4,45 % |
| Microsoft | 51 | 4,38 % |
| AMD | 28 | 2,94 % |
| Intel | 23 | 2,19 % |

El beneficio neto y el beneficio operativo son las partidas que presentan un mayor número de grupos con distintos valores, con 32 y 31 casos respectivamente.

Un ejemplo representativo es la deuda no corriente de AMD correspondiente al cierre del 26/12/2015, que aparece publicada con tres importes diferentes: 2.025, 2.000 y 2.007 millones de dólares.

Estas diferencias pueden deberse a reformulaciones, reclasificaciones o cambios en la presentación contable, aunque su causa exacta no ha sido confirmada.

Se conservarán todas las versiones publicadas y sus fechas de presentación. Eliminar las repeticiones indiscriminadamente supondría perder 5.151 registros e información relevante sobre la disponibilidad temporal de los datos.

### 4.4. Análisis temporal

#### 4.4.1. Naturaleza contable y clasificación de periodos

Se ha comprobado que las 24 etiquetas contables pueden dividirse en dos grandes grupos:
- Variables de stock: activos, pasivos, efectivo, deuda y patrimonio neto. Representan magnitudes medidas en una fecha concreta.
- Variables de flujo: ingresos, beneficio neto y beneficio operativo. Representan magnitudes correspondientes a un intervalo temporal.

Se han identificado 18 etiquetas de stock y 6 etiquetas de flujo, con 5.857 y 3.450 registros respectivamente.

Para las variables de flujo se ha calculado la duración de cada observación, obteniendo periodos comprendidos entre 90 y 371 días.

La distribución de las duraciones ha permitido distinguir cuatro grandes intervalos contables.

| Tipo de periodo | Duración utilizada | Registros |
|---|---|---:|
| Stock | Sin fecha de inicio | 5.857 |
| Trimestral | 80-100 días | 1.922 |
| Semestral | 170-195 días | 435 |
| Nueve meses | 260-290 días | 423 |
| Anual | 350-380 días | 670 |
| Otros | Fuera de los intervalos | 0 |
| **Total** | | **9.307** |

Todos los registros han podido clasificarse mediante los intervalos establecidos.

También se han identificado 85 observaciones correspondientes a periodos de 371 días, compatibles con ejercicios fiscales de 53 semanas.

Estos resultados confirman que no resulta adecuado imponer duraciones fijas de 90 días para los trimestres o de 365 días para los ejercicios anuales.

La distinción entre stock y flujo será fundamental para evitar agregaciones incorrectas y construir posteriormente las series trimestrales y los indicadores TTM.

#### 4.4.2. Tipos de informes y disponibilidad de la información

Se han identificado cinco tipos de informes financieros.

| Informe | Registros |
|---|---:|
| 10-Q | 6.383 |
| 10-K | 2.704 |
| 8-K | 175 |
| 10-Q/A | 35 |
| DEF 14A | 10 |

Los informes anuales, trimestrales y sus modificaciones representan el 98,01 % de los registros.

El análisis de los informes 8-K ha permitido identificar un importe publicado antes que su equivalente en los informes principales y otro importe sin coincidencia exacta en dichos informes.

Por este motivo, se conservarán los informes 8-K y DEF 14A como fuentes complementarias, diferenciándolos de los informes principales.

**Retraso de publicación**

Se ha analizado el tiempo transcurrido entre el cierre contable y la fecha de presentación del informe.

| Estadístico | Todas las publicaciones | Primera publicación observada |
|---|---:|---:|
| Media | 231,61 días | 58,59 días |
| Mediana | 160 días | 30 días |
| Percentil 75 | 394 días | 34 días |
| Mínimo | 18 días | 18 días |
| Máximo | 1.574 días | 1.154 días |

Los retrasos elevados se explican, al menos en parte, por la publicación de información histórica en informes posteriores.

La primera publicación observada proporciona una aproximación más representativa de la disponibilidad inicial de la información dentro de nuestra muestra.

Este análisis será especialmente relevante para evitar el data leakage durante el desarrollo de los modelos predictivos.

No deberá utilizarse información cuya fecha de presentación sea posterior a la fecha de predicción.

### 4.5. Análisis estadístico

Se han realizado estadísticos descriptivos diferenciando empresa, etiqueta contable y tipo de periodo, evitando mezclar magnitudes económicas de distinta naturaleza.

Se ha prestado especial atención al beneficio operativo trimestral por su importancia dentro de Equity Intelligence.

**Beneficio operativo trimestral**

Importes expresados en millones de USD.

| Empresa | Media | Mediana | Mínimo | Máximo |
|---|---:|---:|---:|---:|
| AMD | 129,03 | 63 | -580 | 2.832 |
| Intel | 2.698,68 | 3.694 | -9.057 | 7.349 |
| Microsoft | 11.808,64 | 7.969 | -2.053 | 45.915 |
| NVIDIA | 4.375,31 | 554 | -230,965 | 63.734 |

Los diagramas de cajas y los gráficos de dispersión temporal han permitido identificar:
- Una tendencia histórica de crecimiento del beneficio operativo de Microsoft.
- Un crecimiento especialmente elevado de NVIDIA durante los últimos años.
- Una evolución favorable de AMD respecto a determinados periodos históricos.
- Un deterioro de los resultados operativos de Intel en determinados periodos recientes.

Estos estadísticos incluyen publicaciones repetidas, por lo que todavía no representan series trimestrales consolidadas.

**Análisis de los signos de los importes**

| Tipo de valor | Registros |
|---|---:|
| Negativos | 327 |
| Iguales a cero | 153 |
| Positivos | 8.827 |

Los valores negativos aparecen exclusivamente en el beneficio neto, el beneficio operativo y el patrimonio neto, partidas que pueden presentar importes negativos económicamente válidos.

Los valores iguales a cero se concentran principalmente en partidas de deuda financiera y determinados componentes patrimoniales.

No se han encontrado evidencias suficientes para eliminar los valores extremos identificados.

Por tanto:
- No se eliminarán automáticamente los valores atípicos.
- Se conservarán las pérdidas y patrimonios negativos.
- Se mantendrán los importes iguales a cero.
- No se sustituirán valores ausentes por ceros.

### 4.6. Cobertura histórica y trimestral

Se ha estudiado un intervalo objetivo de aproximadamente diez años, comprendido entre el 01/10/2016 y el 30/09/2026.

Dentro de este periodo se han identificado 5.139 registros, equivalentes al 55,22 % de la muestra original.

Utilizando la partida Assets como referencia, se han identificado los siguientes cierres contables:

| Empresa | Cierres observados | Primer cierre | Último cierre |
|---|---:|---|---|
| AMD | 40 | 31/12/2016 | 26/09/2026 |
| Intel | 41 | 01/10/2016 | 26/09/2026 |
| Microsoft | 40 | 31/12/2016 | 30/09/2026 |
| NVIDIA | 40 | 30/10/2016 | 26/07/2026 |
| **Total** | **161** | | |

Las distancias entre cierres consecutivos se encuentran comprendidas entre 90 y 98 días.

No se han detectado discontinuidades trimestrales aparentes entre los cierres observados.

**Cobertura de las principales partidas financieras**

| Concepto | AMD | INTC | MSFT | NVDA |
|---|---:|---:|---:|---:|
| Activo total | 100 % | 100 % | 100 % | 100 % |
| Activo corriente | 100 % | 100 % | 100 % | 100 % |
| Pasivo total directo | 0 % | 0 % | 100 % | 100 % |
| Pasivo corriente | 100 % | 100 % | 100 % | 100 % |
| Efectivo | 100 % | 68,29 % | 100 % | 100 % |
| Patrimonio dominante | 100 % | 100 % | 100 % | 100 % |
| Ingresos trimestrales directos | 87,50 % | 75,61 % | 85 % | 85 % |
| Beneficio operativo trimestral directo | 87,50 % | 75,61 % | 85 % | 75 % |

El análisis de cobertura ha permitido identificar limitaciones relacionadas principalmente con el efectivo de Intel, el pasivo total de AMD e Intel y la disponibilidad directa de los resultados trimestrales.

**Reconstrucción potencial del cuarto trimestre**

La ausencia de determinados resultados trimestrales es compatible con la falta de observaciones individuales de Q4. Se ha investigado esta posibilidad sin dar por realizada la reconstrucción.

Se ha estudiado la posibilidad de reconstruir estos importes mediante la diferencia entre el resultado anual y el acumulado de los primeros nueve meses:

\[
Q4 = FY - 9M
\]

Para ello se ha exigido que las observaciones correspondan a la misma empresa, etiqueta contable, unidad monetaria y fecha de inicio del ejercicio.

También se ha comprobado que la duración resultante sea compatible con un trimestre.

Se han identificado 81 combinaciones candidatas para realizar esta reconstrucción.

| Variable | Cierres directos | Cierres potencialmente recuperables | Cobertura potencial |
|---|---:|---:|---:|
| Ingresos trimestrales | 134 | 27 | 100 % |
| Beneficio operativo trimestral | 130 | 31 | 100 % |

Este resultado es especialmente favorable para la construcción de la variable objetivo del proyecto:

\[
Margen\ operativo_{TTM} =
\frac{Beneficio\ operativo_{TTM}}
{Ingresos_{TTM}}\times 100
\]

No obstante, la cobertura potencial no garantiza todavía que todos los importes y versiones contables sean compatibles.

La reconstrucción definitiva de los trimestres y el cálculo de las variables TTM se realizarán durante la construcción de la capa Gold.

### 4.7. Compatibilidad contable

**Etiquetas de ingresos**

Se han comparado las distintas etiquetas de ingresos dentro de un mismo informe financiero.

| Empresa | Etiquetas comparadas | Comparaciones | Coincidencia |
|---|---|---:|---:|
| AMD | Revenues / RevenueFromContract... | 4 | 100 % |
| AMD | SalesRevenueNet / SalesRevenueGoodsNet | 70 | 100 % |
| Microsoft | SalesRevenueNet / SalesRevenueGoodsNet | 26 | 0 % |
| NVIDIA | Revenues / RevenueFromContract... | 3 | 100 % |

Los resultados muestran que la equivalencia entre etiquetas puede depender de la empresa y del periodo analizado.

Se conservarán las etiquetas originales y se estudiará su homogeneización posteriormente. No se utilizará automáticamente SalesRevenueGoodsNet como medida de ingresos totales.

**Efectivo de Intel**

Se han identificado 13 cierres sin información de efectivo ordinario, concentrados entre diciembre de 2021 y marzo de 2025.

Se ha encontrado una etiqueta alternativa que incluye efectivo restringido y que cubre los 13 cierres.

Sin embargo, la comparación de ambas etiquetas ha revelado una diferencia de 447 millones USD en diciembre de 2025.

Por tanto, no pueden considerarse directamente equivalentes.

Se mantendrá la cobertura actual del efectivo ordinario de Intel, del 68,29 %, hasta disponer de información que permita completar las ausencias de manera justificada.

**Reconstrucción del pasivo total**

AMD e Intel no presentan datos directos bajo la etiqueta `Liabilities` en la extracción analizada.

Se ha estudiado la reconstrucción del pasivo mediante la identidad contable:

\[
Pasivo = Activo - Patrimonio
\]

La comparación con los importes publicados directamente ha mostrado los siguientes resultados:

| Empresa | Comparaciones | Coincidencia |
|---|---:|---:|
| Microsoft | 77 | 100 % |
| NVIDIA | 78 | 88,46 % |

Aunque existen componentes para calcular la diferencia entre activo y patrimonio dominante en todos los cierres, la fórmula no puede aplicarse universalmente sin considerar otros componentes patrimoniales.

La existencia de participaciones no controladoras y patrimonio temporal requiere especial precaución en AMD e Intel.

**Homogeneización de la deuda financiera**

Se han investigado distintas relaciones entre las etiquetas de deuda corriente y no corriente.

Los resultados muestran diferencias de alcance entre determinadas etiquetas y la existencia de posibles solapamientos.

| Relación contrastada dentro del mismo informe | Empresa | Comparaciones | Coincidencia |
|---|---|---:|---:|
| `DebtCurrent` = `ShortTermBorrowings` + `LongTermDebtCurrent` | INTC | 4 | 0 % |
| `LongTermDebt` = `LongTermDebtCurrent` + `LongTermDebtNoncurrent` | INTC | 32 | 81,25 % |
| Misma relación de deuda a largo plazo | MSFT | 77 | 76,62 % |
| Misma relación de deuda a largo plazo | NVDA | 40 | 100 % |

La cobertura de los cierres con al menos una fórmula candidata para obtener la deuda financiera total es:

| Empresa | Cobertura potencial |
|---|---:|
| AMD | 57,50 % |
| Intel | 100 % |
| Microsoft | 17,50 % |
| NVIDIA | 55 % |
| **Cobertura global** | **57,76 %** |

Las fórmulas analizadas disponen de los componentes necesarios en 93 de los 161 cierres, aunque todavía debe validarse su compatibilidad contable.

No se sumarán indiscriminadamente las partidas de deuda ni se sustituirán componentes ausentes por ceros, evitando posibles errores de doble contabilización.

### 4.8. Conclusiones del EDA

El análisis exploratorio ha permitido comprobar que los datos adquiridos presentan una calidad estructural favorable y una continuidad temporal adecuada entre los cierres observados.

**Resumen de viabilidad de los indicadores**

| Indicador o componente | Cobertura identificada | Situación |
|---|---:|---|
| Componentes del ratio de liquidez | 100 % | Favorable |
| Ingresos trimestrales | 100 % potencial | Pendiente de reconstrucción |
| Beneficio operativo trimestral | 100 % potencial | Pendiente de reconstrucción |
| Efectivo ordinario | 91,93 % | Limitación en Intel |
| Pasivo total directo | 49,69 % | Requiere reconstrucción validada |
| Deuda financiera | 57,76 % potencial | Requiere homogeneización |

Los resultados respaldan la continuación del proyecto Equity Intelligence, especialmente por la disponibilidad potencial de las partidas necesarias para construir el margen operativo TTM.

Sin embargo, todavía existen limitaciones relacionadas con la cobertura del efectivo, la reconstrucción del pasivo y la compatibilidad de las etiquetas de deuda financiera.

También deberá tenerse en cuenta que los 9.307 registros financieros se reducirán inicialmente a aproximadamente 161 observaciones empresa-trimestre durante la construcción del conjunto analítico. El tamaño efectivo de la muestra será menor tras incorporar las ventanas temporales y las variables objetivo del modelo predictivo.

A partir de estos resultados se ha desarrollado el pipeline de limpieza descrito en el apartado 5, conservando la granularidad original, las versiones contables y la trazabilidad temporal.

Posteriormente, mediante SQL, se abordará la integración de las partidas, la homogeneización contable, la reconstrucción de los periodos trimestrales y el cálculo de los indicadores financieros correspondientes a la capa Gold.

Las decisiones derivadas de este diagnóstico se recogen en el apartado 5. Las evidencias gráficas (nulos, histograma de duraciones, diagramas de cajas, evolución temporal, mapa de calor y cobertura potencial de Q4) pueden consultarse en el [notebook de EDA](../../notebooks/01_python/02_eda.ipynb).

---

## 5. Pipeline de limpieza con Python

### 5.1. Entrada y transformaciones

El notebook [03_limpieza_datos.ipynb](../../notebooks/01_python/03_limpieza_datos.ipynb) parte del CSV intermedio y aplica transformaciones sobre una copia, sin modificar los archivos originales. Las rutas se construyen desde la raíz del repositorio para evitar dependencias de un ordenador concreto.

| Diagnóstico | Transformación o decisión | Justificación |
|---|---|---|
| Fechas como texto | Convertir `start`, `end`, `filed` a datetime | Operaciones y controles temporales; detenerse ante fechas inválidas |
| Ejercicio fiscal decimal | Convertir `fy` a `Int64` nullable | Representar años enteros sin imputar ausencias |
| Identificadores | Mantener CIK y `accn` como texto | Conservar ceros iniciales y trazabilidad |
| Nulos estructurales y opcionales | Conservarlos | Evitar imputaciones injustificadas |
| Sin duplicados exactos | Validar sin eliminar filas | Conservar la muestra íntegra |
| Repeticiones y posibles reformulaciones | Mantener todas las publicaciones | Evitar pérdida de versiones y riesgo de información futura |
| Valores negativos, ceros y extremos | Conservar si no hay evidencia de error | Pueden representar resultados económicos válidos |
| Diferentes tipos de informes | Añadir `tipo_informe` | Distinguir fuentes principales y complementarias |
| Stock y flujo | Añadir `tipo_variable` según etiqueta | Validar independientemente la presencia de fecha inicial |
| Periodos diferentes | Añadir `duracion_dias` y `tipo_periodo` | Respetar calendarios fiscales y evitar agregaciones incompatibles |
| Disponibilidad temporal | Añadir `retraso_publicacion_dias` | Facilitar la selección temporal posterior |

Los intervalos de clasificación para flujo son 80–100 días (trimestral), 170–195 (semestral), 260–290 (nueve meses) y 350–380 (anual). Son reglas adaptadas a esta muestra y deberán revisarse al ampliarla. Se han añadido cinco variables sin alterar los importes originales.

La limpieza no reconstruye Q4, no integra partidas de diferentes empresas ni calcula ratios. Tampoco sustituye componentes ausentes por cero.

---

## 6. Resultados de la limpieza

### 6.1. Validaciones y comparación antes/después

Las validaciones detienen el proceso ante incumplimientos de las reglas establecidas. Se comprobó el formato y correspondencia de los cuatro CIK, la presencia de campos obligatorios, la ausencia de duplicados exactos, la coherencia de fechas, la clasificación de periodos e informes, y los signos de determinadas partidas.

Los siete controles temporales han resultado satisfactorios, sin incidencias. Se han conservado los cuatro identificadores CIK y las 13 columnas originales, incluidos los nulos.

En 314 comparaciones del mismo informe, empresa, cierre y unidad, `Assets` coincide exactamente con `LiabilitiesAndStockholdersEquity`. Este control valida los dos totales publicados, no la reconstrucción de cada componente del balance.

| Indicador | Original | Silver | Diferencia |
|---|---:|---:|---:|
| Registros | 9.307 | 9.307 | 0 |
| Columnas | 13 | 18 | +5 |
| Empresas | 4 | 4 | 0 |
| Etiquetas contables | 24 | 24 | 0 |
| Informes distintos | 280 | 280 | 0 |
| Duplicados exactos | 0 | 0 | 0 |
| Nulos en las 13 columnas originales | 11.687 | 11.687 | 0 |
| Importes negativos | 327 | 327 | 0 |
| Importes iguales a cero | 153 | 153 | 0 |
| Importes positivos | 8.827 | 8.827 | 0 |
| Grupos contables | 4.156 | 4.156 | 0 |
| Grupos con observaciones repetidas | 2.202 | 2.202 | 0 |
| Grupos con importes distintos | 146 | 146 | 0 |

Se compararon íntegramente las trece columnas originales tras revertir los cambios de formato y se verificó la igualdad mediante `pd.testing.assert_frame_equal`. La exportación se realizó primero a un archivo temporal; se volvió a leer con los tipos correspondientes y solo tras comprobar su igualdad con el DataFrame se sustituyó el archivo definitivo.

**Resultado:** 100 % de registros conservados, cuatro tipos normalizados, cinco columnas incorporadas y cero incidencias en los controles finales de la muestra. Los nulos de `duracion_dias` en las observaciones de stock son estructurales y no se contabilizan como nuevos nulos de las columnas originales.

### 6.2. Salida: capa Silver y delimitación del trabajo

El archivo resultante es `data/silver/financial_facts_silver.csv` (9.307 filas, 18 columnas, aproximadamente 1,38 MB, UTF-8, fechas ISO `YYYY-MM-DD`). Se mantiene el formato largo por observación y publicación.

| Operación | Silver (Python) | Gold (SQL) |
|---|:---:|:---:|
| Normalización de tipos de datos | ✅ | |
| Tratamiento justificado de valores ausentes | ✅ | |
| Control de duplicados | ✅ | |
| Validación de fechas e identificadores | ✅ | |
| Control de signos y totales del balance | ✅ | |
| Clasificación de informes | ✅ | |
| Clasificación de stock y flujo | ✅ | |
| Clasificación de periodos y cálculo de su duración | ✅ | |
| Cálculo del retraso de publicación | ✅ | |
| Conservación de versiones contables | ✅ | |
| Exportación y validación de los datos limpios | ✅ | |
| Homogeneización financiera y equivalencia de etiquetas | | ⏳ |
| Recuperación justificada de efectivo | | ⏳ |
| Selección temporal de las versiones contables | | ⏳ |
| Reconstrucción del cuarto trimestre | | ⏳ |
| Reconstrucción del pasivo total | | ⏳ |
| Cálculo de la deuda financiera total | | ⏳ |
| Integración de partidas | | ⏳ |
| Cálculo de ratios financieros | | ⏳ |
| Cálculo del margen operativo TTM | | ⏳ |
| Construcción del conjunto de datos analítico | | ⏳ |

✅ Completado en esta actividad. 

⏳ Pendiente de validación y desarrollo en fases posteriores.

El CSV no almacena tipos. Para su importación a SQL se deberán documentar fechas como `DATE`, identificadores como texto, importes como enteros de suficiente capacidad (`BIGINT`) y ejercicios y duraciones como enteros que admitan nulos. Los campos vacíos no deben interpretarse automáticamente como cero.

---

## 7. Conclusiones y viabilidad

El estudio de viabilidad respalda la continuación de Equity Intelligence. Se dispone de una muestra financiera real, con calidad estructural favorable y continuidad de cierres observados, así como de un pipeline de limpieza que conserva todas las observaciones y sus publicaciones.

La liquidez dispone de cobertura completa de sus componentes; la reconstrucción trimestral ofrece una cobertura potencial del 100 % para los ingresos y el beneficio operativo. El efectivo de Intel, el pasivo de AMD e Intel y la deuda financiera siguen siendo las principales limitaciones (véase el resumen del apartado 4.8).

La cobertura potencial de los resultados trimestrales es especialmente prometedora para el objetivo predictivo, pero no implica disponer ya de un TTM válido en todos los cierres. Será necesario comprobar cuatro trimestres consecutivos, denominadores válidos, versiones compatibles y fechas de disponibilidad. Los datos anteriores a la ventana objetivo pueden contribuir a formar las primeras ventanas TTM.

La muestra efectiva del modelo será mucho menor que las 9.307 filas iniciales: se parte de 161 cierres empresa-periodo en la ventana objetivo antes de incorporar variables históricas y objetivos a cuatro trimestres. La selección de cuatro empresas de un mismo sector y el tamaño de muestra limitan la generalización. La futura evaluación deberá respetar el orden temporal y contrastar el modelo con una referencia sencilla antes de aumentar su complejidad.

Como próximos pasos se validarán las definiciones contables y las reconstrucciones en Gold, se calcularán los indicadores y se evaluará la ampliación progresiva de la muestra. Si alguna partida no puede recuperarse con garantías, se documentará su ausencia o se reducirá el alcance del indicador, en lugar de introducir valores supuestos.

La capa Silver constituye la salida de esta actividad y la entrada de la siguiente fase de integración y explotación mediante SQL.

---

## 8. Reproducibilidad y documentación

1. Clonar el repositorio y abrir su raíz en VS Code.
2. Crear y activar un entorno virtual Python. Una vez incorporado el archivo `requirements.txt` al repositorio, instalar las dependencias mediante `python -m pip install -r requirements.txt` y seleccionar ese entorno como kernel de Jupyter.
3. Configurar localmente el contacto válido del `User-Agent` que utiliza el notebook de adquisición, sin publicar el correo personal.
4. Para reproducir exactamente la muestra, recuperar los cuatro JSON originales correspondientes a los metadatos de adquisición y conservarlos en `data/raw/`. Si se realiza una nueva descarga, se tratará de una instantánea diferente que puede modificar los resultados y los controles específicos de dimensiones.
5. Ejecutar los notebooks desde el principio y en el siguiente orden, reiniciando el kernel antes de cada ejecución completa:

| Orden | Notebook | Entrada y salida |
|---|---|---|
| 1 | [Adquisición](../../notebooks/01_python/01_descarga_datos.ipynb) | API o JSON locales → CSV intermedio y metadatos |
| 2 | [EDA](../../notebooks/01_python/02_eda.ipynb) | CSV intermedio y JSON originales → diagnóstico y evidencias |
| 3 | [Limpieza](../../notebooks/01_python/03_limpieza_datos.ipynb) | CSV intermedio → CSV Silver validado |

El procedimiento conserva la instantánea RAW cuando los archivos ya existen. La versión revisada del notebook de adquisición comienza con una consulta exploratoria a Microsoft, incluso cuando existen los JSON locales, por lo que su ejecución completa actualmente requiere acceso a internet. La extracción consolidada se realiza sobre los archivos RAW locales. Una consulta nueva no tiene por qué coincidir con una instantánea anterior; no debe sustituirse esta última automáticamente. El pipeline contiene comprobaciones específicas de la muestra de 9.307 registros, que deberán revisarse ante una actualización deliberada de los datos.

**Documentación complementaria:** [README principal](../../README.md), [reglas de versionado](../../.gitignore) y [propuesta inicial](00_ideas.md). El archivo `data/README.md` y `requirements.txt` deben completarse o comprobarse antes de la entrega; no se ha verificado su presencia en la versión actual del repositorio.

Las dependencias utilizadas comprenden `pandas`, `numpy`, `requests`, `matplotlib`, `seaborn` y un entorno Jupyter con `ipykernel`. El notebook de adquisición revisado registra Python 3.12.7. Las versiones exactas de las librerías deberán documentarse a partir del entorno que reproduce los notebooks.

La revisión final debe comprobar los enlaces, la configuración de privacidad del User-Agent, el acceso a la instantánea RAW y la ejecución completa de los tres notebooks desde un kernel reiniciado. Los resultados de Silver ya se han validado mediante su exportación y posterior lectura.
