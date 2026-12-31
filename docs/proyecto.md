# Equity Intelligence — Definición del proyecto

## 1. Descripción del proyecto

**Equity Intelligence: plataforma inteligente de análisis financiero y evaluación de oportunidades de inversión mediante Machine Learning** es un proyecto orientado al análisis fundamental de empresas tecnológicas estadounidenses cotizadas en bolsa.

El objetivo es desarrollar una plataforma interactiva que permita evaluar la situación económica y financiera de distintas compañías a partir de sus estados financieros históricos, combinando técnicas de análisis financiero, estadística y Machine Learning.

La plataforma proporcionará información estructurada, visual e interpretable que facilite la comprensión de la salud financiera de las empresas y sirva como apoyo en la evaluación de posibles oportunidades de inversión.

## 2. Problema identificado

Los inversores particulares encuentran diferentes dificultades a la hora de analizar empresas cotizadas:

- **Fragmentación de la información:** necesidad de consultar diferentes fuentes para obtener información financiera relevante.
- **Complejidad del análisis financiero:** dificultad para interpretar estados financieros e indicadores económicos.
- **Dificultad para comparar empresas:** diferencias en la presentación de los datos, los periodos contables y las métricas financieras.
- **Falta de contextualización:** disponer de numerosos indicadores no implica necesariamente comprender su significado o relevancia.
- **Incertidumbre sobre la evolución futura:** dificultad para evaluar cómo podría evolucionar la situación financiera de una empresa.

El proyecto pretende abordar estas dificultades mediante una herramienta que centralice, transforme y presente la información financiera de forma accesible y fundamentada.

## 3. Usuario objetivo

El producto está dirigido principalmente a inversores particulares con conocimientos financieros básicos o intermedios, interesados en analizar empresas cotizadas antes de tomar decisiones de inversión.

La plataforma pretende facilitar el acceso y la interpretación de la información financiera sin exigir conocimientos avanzados de programación, estadística o Machine Learning.

El producto no pretende sustituir el criterio del inversor ni proporcionar recomendaciones directas de compra o venta, sino ofrecer información cuantitativa que complemente su proceso de análisis.

## 4. Propuesta de valor

La propuesta de valor de Equity Intelligence consiste en integrar el análisis financiero tradicional, la ciencia de datos y el Machine Learning en una única plataforma orientada al usuario.

El producto combinará tres dimensiones:

- **Análisis fundamental:** evaluación de la situación financiera de las empresas mediante indicadores de posición de caja, endeudamiento, solvencia y liquidez.
- **Análisis estadístico y predictivo:** estudio de la evolución histórica de las variables financieras y estimación del margen operativo TTM a cuatro trimestres vista.
- **Visualización e interpretación:** presentación de resultados mediante gráficos, comparativas e indicadores que faciliten su comprensión.

Se pretende que el usuario no solo pueda consultar los resultados, sino también comprender las variables que intervienen en el análisis y las limitaciones asociadas a las estimaciones.

## 5. Justificación de la elección del proyecto

La selección de Equity Intelligence se fundamenta en su capacidad para abordar un problema real mediante la integración de las diferentes competencias adquiridas durante el máster.

Durante la actividad 1 se ha realizado un estudio de viabilidad basado en la adquisición, el análisis exploratorio y la limpieza de información financiera procedente de SEC EDGAR.

Los principales resultados obtenidos han sido:

- Acceso efectivo a información financiera pública mediante una API.
- Obtención de 9.307 observaciones financieras.
- Disponibilidad de información de cuatro empresas tecnológicas estadounidenses.
- Identificación de 24 etiquetas contables.
- Generación de una capa Silver de 18 columnas.
- Conservación del 100 % de las observaciones originales.
- Cobertura completa de los componentes necesarios para calcular el ratio de liquidez.
- Cobertura potencial del 100 % de los ingresos y del beneficio operativo trimestral, pendiente de validar las reconstrucciones contables.

Estos resultados respaldan la viabilidad inicial del proyecto y justifican su continuidad.

No obstante, el análisis también ha identificado limitaciones relacionadas con la disponibilidad de determinadas partidas financieras, la homogeneización contable y el tamaño efectivo de la muestra para el desarrollo de modelos predictivos.

Por este motivo, se ha acotado el alcance inicial al análisis fundamental de empresas tecnológicas estadounidenses, utilizando SEC EDGAR como fuente principal de información.

Los resultados detallados del estudio de viabilidad se encuentran disponibles en la [Actividad 1: Python, fuentes de datos, EDA y limpieza](entregas/01_python.md).

## 6. Producto mínimo viable (MVP)

### 6.1. Funcionalidades incluidas

### 6.2. Funcionalidades fuera del alcance inicial

## 7. Alcance de los datos

### 7.1. Empresas seleccionadas

### 7.2. Fuentes de datos

### 7.3. Cobertura temporal

### 7.4. Indicadores financieros

## 8. Arquitectura general del proyecto

## 9. Limitaciones y riesgos

## 10. Estado actual del proyecto