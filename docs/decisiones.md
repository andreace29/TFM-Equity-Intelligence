# Equity Intelligence — Registro de decisiones

## 1. Objetivo del documento

Este documento recoge las principales decisiones adoptadas durante el desarrollo de Equity Intelligence, junto con sus justificaciones y su impacto sobre el alcance, los datos, la arquitectura y la implementación del proyecto.

El registro se actualizará progresivamente durante las diferentes actividades del Trabajo Fin de Máster.

## 2. Registro de decisiones

| ID | Actividad | Decisión | Justificación | Impacto | Estado |
|---|---|---|---|---|---|
| D001 | Python | Seleccionar Equity Intelligence como proyecto | Viabilidad inicial de acceso a datos financieros y aplicación de las competencias del máster | Define el producto que se desarrollará | Adoptada |
| D002 | Python | Utilizar SEC EDGAR como fuente principal | Disponibilidad de información financiera pública y estructurada mediante API | Fuente principal de las capas Raw y Silver | Adoptada |
| D003 | Python | Centrarse en empresas tecnológicas estadounidenses | Acotar el alcance y favorecer la comparabilidad contable | Limita el universo inicial de empresas | Adoptada |
| D004 | Python | Utilizar Microsoft, NVIDIA, AMD e Intel como muestra inicial | Facilitar el estudio de viabilidad y controlar la complejidad | Cuatro empresas en la muestra inicial | Adoptada |
| D005 | Python | Priorizar el análisis fundamental | Ajustar el alcance a la información financiera disponible | El análisis técnico queda fuera del alcance inicial | Adoptada |
| D006 | Python | Conservar todas las versiones de las observaciones contables | Mantener la trazabilidad y evitar la pérdida de información temporal | La selección de versiones se realizará en Gold | Adoptada |
| D007 | Python | No sustituir automáticamente los valores ausentes por cero | Evitar introducir información financiera incorrecta | Se mantienen los valores ausentes justificados | Adoptada |
| D008 | Python | Conservar los valores negativos y extremos económicamente válidos | Pueden representar pérdidas o situaciones financieras reales | Se evita eliminar información relevante | Adoptada |
| D009 | Python | Diferenciar variables de stock y flujo | Evitar agregaciones de magnitudes contables incompatibles | Facilita la construcción de indicadores financieros | Adoptada |
| D010 | Python | Conservar las fechas de presentación de los informes | Controlar la disponibilidad temporal y prevenir fugas de información | Permite construir conjuntos de datos adecuados para Machine Learning | Adoptada |
| D011 | Python | Trasladar las reconstrucciones y la homogeneización contable a Gold | Separar la limpieza de las transformaciones financieras | Las transformaciones se implementarán principalmente mediante SQL | Adoptada |
| D012 | Python | Establecer el margen operativo TTM a cuatro trimestres vista como objetivo predictivo | Adaptar el objetivo a los datos fundamentales disponibles | Define la variable objetivo del futuro modelo | Adoptada |
| D013 | Python | Evaluar inicialmente una regresión Ridge frente a una referencia de persistencia | Controlar la complejidad del modelo y establecer una referencia de rendimiento | Define la estrategia inicial de evaluación predictiva | Planificada |
| D014 | Actividad 2 - SQL | Mantener las cuatro empresas actuales para el desarrollo inicial de la capa Gold | Disponibilidad de datos previamente procesados y validados en la capa Silver | Diseñar un modelo de datos escalable que permita incorporar nuevas empresas | Adoptada para el desarrollo inicial |


## 3. Decisiones de la actividad 2: SQL

Pendiente de completar durante el diseño y la implementación del modelo de datos y la capa Gold.