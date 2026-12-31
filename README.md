# Equity Intelligence

**Análisis fundamental de empresas y predicción del margen operativo mediante Data Science y Machine Learning**

Proyecto de máster orientado al análisis de la situación económico-financiera de empresas tecnológicas estadounidenses a partir de sus estados financieros históricos.

![Python](https://img.shields.io/badge/Python-3.12.7-3776AB)
![Fuente](https://img.shields.io/badge/Fuente-SEC%20EDGAR-24557A)
![Estado](https://img.shields.io/badge/Actividad%201-Silver%20generada-238636)

## 1. Objetivos del proyecto

Equity Intelligence persigue dos objetivos complementarios:

- **Análisis fundamental descriptivo:** estudiar la posición de caja, el endeudamiento, la solvencia y la liquidez de las empresas.
- **Análisis predictivo:** estimar el margen operativo TTM (*Trailing Twelve Months*) a cuatro trimestres vista mediante modelos de Machine Learning, respetando la disponibilidad temporal de la información financiera.

La muestra inicial se ha acotado a cuatro empresas para estudiar la viabilidad del proyecto antes de ampliar su alcance. En esta primera actividad se ha trabajado con datos financieros reales de [SEC EDGAR — Company Facts API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces).

| Empresa | Ticker |
|---|---|
| Microsoft | MSFT |
| NVIDIA | NVDA |
| Advanced Micro Devices | AMD |
| Intel | INTC |

## 2. Equipo

| Integrante | Usuario de GitHub |
|---|---|
| Andrea Colorado Esteban | [andreace29](https://github.com/andreace29) |
| Inés Macau Fernandes Rosa | [inesrosa865746352](https://github.com/inesrosa865746352) |
| Iñaky Mira Payá | [inakymirapaya](https://github.com/inakymirapaya) |
| Saray Suárez Pérez | [Saraysp](https://github.com/Saraysp) |

## 3. Estado del proyecto

| Fase | Estado |
|---|---|
| Definición y selección de la propuesta | ✅ Completada |
| Adquisición de datos financieros | ✅ Completada |
| Análisis exploratorio de datos (EDA) | ✅ Completado |
| Pipeline de limpieza y validación | ✅ Completado |
| Generación de la capa Silver | ✅ Completada |
| Integración, reconstrucción contable e indicadores en SQL (Gold) | 🔄 En progreso |
| Modelado predictivo y desarrollo del producto | ⏳ Pendiente |

### Resultados de la actividad 1 — Python

| Indicador | Resultado |
|---|---:|
| Empresas | 4 |
| Etiquetas contables | 24 |
| Registros financieros en Interim | 9.307 |
| Registros financieros en Silver | 9.307 |
| Columnas originales / Silver | 13 / 18 |
| Registros conservados | 100 % |
| Duplicados exactos en Silver | 0 |
| Cierres empresa-periodo en el intervalo objetivo | 161 |

La capa Silver está normalizada y validada. Se conservan las distintas publicaciones contables, los importes originales y las fechas de presentación. La reconstrucción trimestral y la homogeneización de los indicadores se abordarán en Gold; todavía existen limitaciones de cobertura del efectivo, del pasivo total y de la deuda financiera.

## 4. Arquitectura de datos

```mermaid
flowchart TD
    A[SEC EDGAR - Company Facts API] --> B[RAW - JSON originales]
    B --> C[INTERIM - Extracción tabular]
    C --> D[EDA - Diagnóstico de calidad]
    C --> E[SILVER - Limpieza con Python]
    D -. Justifica las transformaciones .-> E
    E --> F[GOLD - SQL e indicadores financieros]
    F --> G[Machine Learning y producto]
    classDef pendiente stroke-dasharray: 5 5
    class F,G pendiente
```

| Capa | Finalidad | Estado |
|---|---|---|
| RAW | Conservar las respuestas originales de la API | Disponible en la muestra local |
| Interim | Extraer y organizar las partidas contables seleccionadas | Generada |
| Silver | Normalizar, clasificar y validar sin perder granularidad | Generada |
| Gold | Integrar partidas, reconstruir periodos y calcular ratios y TTM | Pendiente |

El EDA fundamenta las decisiones de limpieza; no constituye una capa de almacenamiento independiente.

## 5. Entregas y documentación

| Documento | Descripción |
|---|---|
| [Actividad 0 — Ideas de proyecto](docs/entregas/00_ideas.md) | Propuestas iniciales del equipo |
| **[Actividad 1 — Python](docs/entregas/01_python.md)** | **Memoria central: fuentes, EDA, limpieza, resultados y viabilidad** |
| [Documentación de los datos](data/README.md) | Origen, estructura, diccionario de variables y reproducción |
| [Descripción del proyecto](docs/proyecto.md) | Documentación general del proyecto |
| [Registro de decisiones](docs/decisiones.md) | Decisiones del equipo |

### Notebooks de la actividad 1 — Python

| Notebook | Finalidad |
|---|---|
| [01_descarga_datos.ipynb](notebooks/01_python/01_descarga_datos.ipynb) | Adquisición, conservación de los JSON y extracción de datos |
| [02_eda.ipynb](notebooks/01_python/02_eda.ipynb) | Análisis exploratorio, diagnóstico y justificación de la limpieza |
| [03_limpieza_datos.ipynb](notebooks/01_python/03_limpieza_datos.ipynb) | Pipeline de limpieza, validaciones y exportación de Silver |

### Notebooks de la actividad 2 — SQL

| Notebook | Finalidad |
|---|---|
| [01_modelo_datos_gold.ipynb](notebooks/02_sql/01_modelo_datos_gold.ipynb) | Diseño del modelo de datos, seguimiento del desarrollo de Gold y validación de resultados |

## 6. Estructura del repositorio

```text
TFM-Equity-Intelligence/
├── alternativas/
├── app/
├── data/
│   ├── raw/
│   ├── interim/
│   ├── silver/
│   └── README.md
├── docs/
│   ├── entregas/
│   │   ├── 00_ideas.md
│   │   ├── 01_python.md
│   │   └── 02_sql.md
│   ├── decisiones.md
│   └── proyecto.md
├── infra/
├── notebooks/
│   ├── 01_python/
│   │   ├── 01_descarga_datos.ipynb
│   │   ├── 02_eda.ipynb
│   │   └── 03_limpieza_datos.ipynb
│   └── 02_sql/
│       └── 01_modelo_datos_gold.ipynb
├── sql/
│   ├── 01_crear_tablas.sql
│   ├── 02_cargar_silver.sql
│   ├── 03_generar_gold.sql
├── src/
├── tests/
├── .gitignore
├── INSTRUCCIONES.md
├── requirements.txt
└── README.md
```

Los archivos de datos generados localmente y el entorno virtual pueden no formar parte de los archivos versionados. Las carpetas reservadas para fases futuras no implican que esas funcionalidades estén implementadas.

## 7. Instalación y configuración

### Requisitos previos

- Python 3.12.7 (versión utilizada en el desarrollo).
- Git y una copia local del repositorio obtenida mediante `git clone`.
- Visual Studio Code con las extensiones Python y Jupyter, o un entorno Jupyter equivalente.
- Conexión a Internet para instalar dependencias y realizar peticiones a la API.

Ejecutar los siguientes comandos desde la raíz del repositorio.

### Windows (PowerShell)

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip check
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

El archivo [`requirements.txt`](requirements.txt) recoge las versiones de las dependencias utilizadas. Comprobar previamente que `python --version` (o `python3 --version`, antes de activar el entorno en macOS/Linux) corresponde a la versión prevista.

En Visual Studio Code, seleccionar el intérprete del entorno virtual mediante **Python: Select Interpreter** y seleccionar ese mismo entorno como kernel de los notebooks.

## 8. Ejecución y reproducción de los resultados

1. Revisar la [documentación de los datos](data/README.md) y obtener la muestra de referencia cuando esté disponible por la vía autorizada.
2. Abrir `01_descarga_datos.ipynb` y configurar un `User-Agent` identificativo con un contacto válido para el acceso a SEC EDGAR. No incorporar datos de contacto personales innecesarios ni credenciales al repositorio.
3. Ejecutar el notebook de adquisición de principio a fin para generar los archivos RAW (si no existen) e Interim.
4. Ejecutar `02_eda.ipynb` para reproducir los análisis y diagnósticos.
5. Ejecutar `03_limpieza_datos.ipynb` para generar y validar `data/silver/financial_facts_silver.csv`.

Los notebooks deben ejecutarse con el kernel del entorno virtual, desde el principio y en orden. El notebook de adquisición contiene una petición inicial a la API, incluso si existen archivos RAW locales.

> **Reproducibilidad:** SEC EDGAR es una fuente dinámica. Una nueva descarga puede producir datos distintos de la muestra de referencia. Para reproducir exactamente las cifras documentadas se necesitan los archivos originales de esa muestra; para regenerar únicamente Silver, basta con disponer del CSV Interim de referencia y ejecutar el notebook de limpieza. Algunos controles están fijados a las dimensiones de la muestra actual y pueden requerir revisión si se actualiza la adquisición. Las peticiones iniciales a la API y las comparaciones con los archivos locales también deberán revisarse si la respuesta de la fuente ha cambiado.

## 9. Fuente de datos y condiciones de uso

La información financiera procede de [SEC EDGAR](https://www.sec.gov/edgar). El acceso y la reutilización se realizarán de acuerdo con las condiciones aplicables a la fuente y con las normas de acceso automatizado de la SEC.

Para más información sobre las variables, las limitaciones, las condiciones de uso y la privacidad, consultar el [README de datos](data/README.md) y la [memoria de la actividad 1](docs/entregas/01_python.md).

---

**Equity Intelligence** · Proyecto académico de Data Science
