# Actividad 1. Python: fuentes de datos, EDA y limpieza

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


### 1.2. Objetivo de esta actividad

En esta actividad se pretende comprobar la viabilidad de obtener y utilizar información financiera de empresas tecnológicas estadounidenses.

Para ello, se utilizará como fuente principal SEC EDGAR, el sistema oficial de consulta de información financiera de la Comisión de Bolsa y Valores de Estados Unidos (SEC).

Se realizará una primera extracción de datos, un análisis exploratorio (EDA) y un proceso de limpieza reproducible utilizando Python.

El resultado será una primera muestra de datos financieros preparada (capa silver), que servirá como punto de partida para las siguientes fases del proyecto.


---


## 2. Datos necesarios y finalidad

### 2.1. Información necesaria

Para desarrollar las funcionalidades iniciales de Equity Intelligence necesitamos información procedente de los estados financieros de las empresas seleccionadas.

Las principales variables que se pretenden obtener son:

| Variable | Descripción | Utilidad |
|---|---|---|
| Revenue | Ingresos totales | Analizar la evolución de la actividad empresarial. |
| Operating Income | Beneficio operativo | Calcular el margen operativo. |
| Cash and Cash Equivalents | Efectivo y equivalentes | Analizar la posición de caja. |
| Total Debt | Deuda total | Evaluar el endeudamiento. |
| Current Assets | Activos corrientes | Calcular indicadores de liquidez. |
| Current Liabilities | Pasivos corrientes | Evaluar las obligaciones a corto plazo. |
| Total Assets | Activos totales | Analizar la solvencia. |
| Total Liabilities | Pasivos totales | Evaluar el peso de las obligaciones financieras. |

También necesitaremos variables de identificación y contexto temporal:

| Variable | Descripción |
|---|---|
| Company | Nombre de la empresa. |
| CIK | Identificador de la empresa en la SEC. |
| Fiscal Year | Ejercicio fiscal. |
| Fiscal Period | Periodo fiscal (trimestre o ejercicio anual). |
| Start | Fecha de inicio del periodo, cuando proceda. |
| End | Fecha de finalización del periodo. |
| Filed | Fecha de presentación del informe. |
| Accession Number | Identificador único del documento presentado. |
| Form | Tipo de informe (10-K, 10-Q, etc.). |
| Frame | Referencia temporal normalizada, cuando esté disponible. |


### 2.2. Relación entre los datos y el producto

La información obtenida permitirá calcular diferentes indicadores financieros y estudiar su evolución histórica.

Por ejemplo:

- Los ingresos y el beneficio operativo permitirán calcular el margen operativo.
- El efectivo disponible permitirá estudiar la posición de caja.
- La deuda y los recursos propios permitirán evaluar el endeudamiento.
- Los activos y pasivos totales permitirán analizar la solvencia.
- Los activos y pasivos corrientes permitirán calcular indicadores de liquidez.

Además, la información histórica permitirá construir posteriormente variables explicativas para los modelos predictivos.


### 2.3. Datos obtenidos y datos pendientes

En esta fase se plantea utilizar SEC EDGAR como fuente principal.

**Datos obtenidos:**
- Informes financieros 10-K y 10-Q localizados para distintas empresas.
- Identificadores CIK de las compañías seleccionadas.
- Referencias a la API oficial de SEC EDGAR.

**Datos pendientes:**
- Descarga automatizada de los datos financieros mediante la API.
- Extracción de las partidas contables necesarias.
- Comprobación de la cobertura histórica disponible.
- Homogeneización de las variables entre empresas.
- Construcción de una muestra consolidada.


---


## 3. Fuentes de datos

### 3.1. Fuente principal: SEC EDGAR

**Origen y acceso**

La fuente principal del proyecto será SEC EDGAR, sistema de información de la Securities and Exchange Commission (SEC) de Estados Unidos.

Esta plataforma permite consultar los informes financieros y otra documentación presentada por las empresas cotizadas.

Para obtener los datos se utilizarán principalmente las siguientes herramientas:

- **Company Facts:** proporciona información financiera estructurada de las empresas mediante datos XBRL en formato JSON.
- **Submissions:** proporciona información sobre los documentos presentados por cada empresa, incluyendo fechas y tipos de informes.

La adquisición se realizará mediante la API oficial de SEC EDGAR.

Documentación oficial:
- SEC EDGAR Application Programming Interfaces (APIs).
- SEC EDGAR Accessing EDGAR Data.

**Método de obtención:** API REST.

**Formato:** JSON.

**Fecha de acceso:** pendiente de completar tras realizar la primera descarga.

**Empresas iniciales:**

| Empresa | CIK |
|---|---|
| Microsoft | 789019 |
| Nvidia | 1045810 |
| Tesla | 1318605 |
| AMD | 2488 |
| Intel | 50863 |
| Meta | 1326801 |

La selección definitiva de empresas dependerá de la disponibilidad y calidad de sus datos históricos.

**Condiciones de uso**

La información procede de una fuente pública oficial de la SEC. No obstante, se revisarán las condiciones de acceso, reutilización y redistribución aplicables a los datos y documentos utilizados.

Se respetarán las políticas de acceso de la API, incluyendo los límites de solicitudes y la identificación del cliente mediante la cabecera User-Agent.

La posibilidad de compartir los datos descargados en el repositorio se comprobará antes de incorporar muestras.

**Protección y privacidad**

Los datos utilizados corresponden a información financiera corporativa publicada por empresas cotizadas.

No se prevé trabajar con datos personales de inversores ni información financiera privada de particulares.

Se conservarán únicamente los campos necesarios para el análisis financiero.

No se incorporarán credenciales ni información privada al repositorio.

**Frecuencia y cobertura**

SEC EDGAR recibe información de las empresas conforme estas presentan sus informes financieros.

Los principales documentos utilizados serán:

- **10-K:** informes anuales.
- **10-Q:** informes trimestrales.

Se pretende construir una serie histórica cercana a diez años, aunque la cobertura real dependerá de cada empresa y de la disponibilidad de las partidas contables.

La frecuencia de publicación es adecuada para el análisis fundamental histórico y la futura construcción de modelos predictivos trimestrales.

**Granularidad y variables**

Los datos de Company Facts representan observaciones de conceptos contables correspondientes a una empresa y a un periodo o fecha determinados.

Es importante distinguir entre:

- Variables de flujo, como ingresos y beneficio operativo, que representan cantidades acumuladas durante un periodo.
- Variables de balance, como efectivo, activos y pasivos, que representan una situación financiera en una fecha concreta.

Se conservarán las fechas de los periodos y las fechas de presentación de los informes para evitar utilizar información que todavía no era pública en el momento de una futura predicción.


---


## 4. EDA: análisis exploratorio de datos

El análisis exploratorio de datos tiene como objetivo estudiar la estructura, calidad, distribución, cobertura temporal y compatibilidad contable de la información financiera obtenida mediante la API Company Facts de SEC EDGAR.

Los resultados de este análisis permitirán identificar los principales problemas del conjunto de datos y justificar las transformaciones que se aplicarán posteriormente durante la construcción de la capa Silver.

El código, los resultados detallados y las visualizaciones del análisis se encuentran disponibles en el notebook [`02_eda.ipynb`](../../notebooks/02_eda.ipynb).

### 4.1. Carga e inspección inicial

Como primera aproximación, se analizó la partida Assets de Microsoft (144 registros, 8 columnas y 70 fechas de cierre distintas). No se detectaron duplicados exactos ni discrepancias entre los importes de activos asociados a una misma fecha. Posteriormente, se amplió el análisis al conjunto consolidado.

El análisis exploratorio ha tenido como objetivo estudiar la estructura, calidad, disponibilidad, cobertura temporal y compatibilidad contable de los datos financieros obtenidos mediante la API Company Facts de SEC EDGAR, así como determinar su adecuación para el desarrollo del proyecto Equity Intelligence.

El análisis se ha realizado sobre el archivo data/interim/financial_facts.csv, generado durante la fase de adquisición.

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
| Diferencias entre activo total y pasivo más patrimonio | 0 de 314 comparaciones |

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

Parte de las ausencias de ingresos y beneficio operativo trimestral se explica por la falta de observaciones individuales correspondientes al cuarto trimestre fiscal.

Se ha estudiado la posibilidad de reconstruir estos importes mediante la diferencia entre el resultado anual y el acumulado de los primeros nueve meses:

\[
Q4 = FY - 9M
\]

Para ello se ha exigido que las observaciones correspondan a la misma empresa, etiqueta contable, unidad monetaria y fecha de inicio del ejercicio.

También se ha comprobado que la duración resultante sea compatible con un trimestre.

Se han identificado 81 combinaciones candidatas para realizar esta reconstrucción.

| Variable | Cierres directos | Cierres recuperables | Cobertura potencial |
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

AMD e Intel no presentan datos directos bajo la etiqueta Liabilities.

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

La siguiente fase consistirá en desarrollar un pipeline de limpieza reproducible que permita generar la capa Silver, conservando la granularidad original, las distintas versiones contables y la trazabilidad temporal.

Posteriormente, mediante SQL, se abordará la integración de las partidas, la homogeneización contable, la reconstrucción de los periodos trimestrales y el cálculo de los indicadores financieros correspondientes a la capa Gold.

**Decisiones de tratamiento derivadas del EDA**

A partir de los resultados del EDA se establecen las siguientes decisiones de tratamiento:

| Elemento | Decisión |
|---|---|
| Fechas | Convertir a datetime y validar |
| Ejercicio fiscal | Convertir a Int64 |
| Identificadores | Conservar como texto |
| Importes financieros | Mantener en USD |
| Nulos estructurales | Conservar |
| Valores negativos válidos | Conservar |
| Valores iguales a cero | Conservar |
| Valores atípicos | No eliminar automáticamente |
| Duplicados exactos | Mantener el control de validación |
| Observaciones repetidas | Conservar las publicaciones |
| Posibles reformulaciones | Conservar las distintas versiones |
| Tipos de informes | Clasificar en principales y complementarios |
| Stock y flujo | Incorporar una clasificación explícita |
| Duración de los periodos | Incorporar una variable calculada |
| Tipo de periodo | Incorporar una clasificación temporal |
| Retraso de publicación | Incorporar una variable calculada |
| Etiquetas contables | Conservar las originales |
| Efectivo ausente de Intel | No imputar |
| Reconstrucción del pasivo y deuda | Reservar para Gold, previa validación |
| Reconstrucción de Q4 | Reservar para Gold |
| Ratios financieros y TTM | Calcular en Gold |
| Histórico disponible | Conservar todos los años |

Se prevé conservar los 9.307 registros originales, siempre que los controles finales del pipeline no detecten incidencias que justifiquen su eliminación.

La limpieza se centrará principalmente en la normalización, clasificación, validación y enriquecimiento de los datos.

---


## 5. Pipeline de limpieza con Python

### 5.1. Carga de los datos originales

Se descargarán los datos financieros desde SEC EDGAR y se conservará una copia original sin modificar en la carpeta `data/raw/`.

Los ficheros originales se utilizarán como referencia para poder reproducir las transformaciones posteriores.


### 5.2. Transformaciones

El proceso de limpieza incluirá las operaciones que resulten necesarias tras el análisis exploratorio:

- Normalización de nombres de variables.
- Conversión de fechas.
- Conversión de valores numéricos.
- Homogeneización de unidades monetarias.
- Identificación de observaciones duplicadas.
- Revisión de valores ausentes.
- Comprobación de periodos fiscales.
- Identificación de observaciones inconsistentes.

Cada transformación estará justificada por los problemas detectados durante el EDA.


### 5.3. Validación

Una vez realizado el proceso de limpieza se comprobará:

- Número de registros conservados.
- Número de registros eliminados y motivo.
- Valores ausentes pendientes.
- Duplicados restantes.
- Tipos de datos.
- Consistencia de las fechas.
- Coherencia de las unidades.
- Disponibilidad de las variables necesarias.


### 5.4. Salida: capa silver

Los datos resultantes se almacenarán en `data/silver/`.

Se utilizará un formato estructurado, preferiblemente CSV o Parquet, que permita su posterior utilización desde SQL.

Se conservarán las variables de identificación, procedencia y temporalidad necesarias para reconstruir el origen de cada observación.


---


## 6. Resultados de la limpieza

Se elaborará una comparación entre los datos originales y los datos preparados.

| Indicador | Antes de la limpieza | Después de la limpieza |
|---|---:|---:|
| Número de filas | Pendiente | Pendiente |
| Número de columnas | Pendiente | Pendiente |
| Valores ausentes | Pendiente | Pendiente |
| Registros duplicados | Pendiente | Pendiente |
| Tipos de datos incorrectos | Pendiente | Pendiente |
| Registros eliminados | - | Pendiente |

Las transformaciones realizadas y sus resultados se explicarán en este apartado.

También se documentarán los problemas que no hayan podido resolverse y sus posibles consecuencias para las siguientes fases del proyecto.


---


## 7. Conclusiones y viabilidad

El objetivo final de esta actividad es determinar si SEC EDGAR proporciona información suficiente y adecuada para desarrollar Equity Intelligence.

Se valorarán los siguientes aspectos:

- Disponibilidad de las partidas contables necesarias.
- Cobertura histórica de las empresas seleccionadas.
- Comparabilidad de los datos entre compañías.
- Calidad y consistencia de las observaciones.
- Posibilidad de automatizar la adquisición.
- Viabilidad de reconstruir series trimestrales.
- Limitaciones derivadas de la estructura de los informes financieros.

También se identificarán las necesidades de información adicionales y los posibles cambios en el alcance del proyecto.

**Conclusión final:** pendiente de completar una vez finalizados el EDA y el pipeline de limpieza.


---


## 8. Reproducibilidad y documentación

El código y los resultados de esta actividad estarán organizados en el repositorio de GitHub `TFM-Equity-Intelligence`.

La estructura prevista será:

- `data/raw/`: datos originales descargados.
- `data/silver/`: datos limpios y preparados.
- `notebooks/`: notebooks de adquisición, análisis exploratorio y limpieza.
- `data/README.md`: instrucciones para obtener y utilizar los datos.
- `requirements.txt`: dependencias necesarias.
- `docs/entregas/01_python.md`: documentación de esta actividad.

El proceso deberá poder ejecutarse desde el principio y en orden, sin depender de modificaciones manuales no documentadas.