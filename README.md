# Pulsar Light Curve Analysis and Folding with Python (EN)

This project analyzes and folds a pulsar light curve using Python, NumPy, Matplotlib and SciPy. It processes up to 1,000 periods, with 1,000 data points per period (1 million data points in total).

## Important: Dataset Requirements

**THE DATA FILE MUST HAVE THE FOLLOWING NAME AND FILE FORMAT: `datos_C_curvaluz_Pulsar.csv`.**

> [!WARNING]
> The original dataset (CSV containing 1,000,000 data points) is not included in this repository due to its file size. The dataset was provided separately for the course. You must have the original file with the exact name specified above to run the analysis.

## Project Description

The code performs the following tasks:

- Processes the raw pulsar light curve data.
- Folds the data over 1,000 periods to obtain an average pulse profile.
- Plots both the raw data and the resulting folded profile.
- Fits the average pulse profile using mathematical models.
- Compares the fitting results to evaluate which model best describes the data.

## Curve-Fitting Models

The code currently includes two curve-fitting models:

- Gaussian model.
- Lorentzian model.

The final model was selected based on the chi-squared calculation. However, additional fitting functions can be implemented in the function-definition section. This would also require adding the corresponding parameter calculations in the data-processing section.

A possible future improvement would be to implement an automatic model-selection procedure based on the same statistical criterion, allowing the code to identify and plot the best-fitting curve without manual selection.

## Files Included

- `Análisis_de_curva_de_luz_de_púlsar_mediante_plegado_y_ajuste_de_modelos LaTeX.pdf`: Final project report.
- `Análisis_de_curva_de_luz_de_púlsar_mediante_plegado_y_ajuste_de_modelos LaTeX.zip`: LaTeX source code used to create the report.
- `PulsarCodeV1.py`: Python source code used for data processing, folding and curve fitting.
- `README.md`: Project description and documentation.

## Notes and Limitations

- The physical units of measurement were not provided for the original data. Therefore, the flux values are expressed in arbitrary units.
- The analysis is configured for up to 1,000 periods, with 1,000 points per period.
- The current implementation compares only Gaussian and Lorentzian models.

## Technologies Used

- Python
- NumPy
- Matplotlib
- SciPy
- LaTeX

  
## Análisis de curva de luz de púlsar mediante Python: plegado y ajuste de modelos (SPA)
Este proyecto analiza y realiza el plegado de una curva de luz de un púlsar utilizando Python, NumPy, Matplotlib y SciPy. El código permite procesar hasta 1.000 períodos, con 1.000 puntos de datos por período (1.000.000 de puntos de datos en total).
## Importante: Requisitos del conjunto de datos
**EL ARCHIVO DE DATOS DEBE TENER EL SIGUIENTE NOMBRE Y FORMATO: datos_C_curvaluz_Pulsar.csv.**
  
> [CUIDADO!]

> El conjunto de datos original (archivo CSV con 1.000.000 de puntos de datos) no está incluido en este repositorio debido a su tamaño. Los datos fueron proporcionados por separado para la asignatura. Para ejecutar el análisis, es necesario disponer del archivo original con el nombre exacto especificado anteriormente.

## Descripción del proyecto
El código realiza las siguientes tareas:
- Procesa los datos originales de la curva de luz del púlsar.
- Pliega los datos a lo largo de 1.000 períodos para obtener un perfil de pulso promedio.
- Grafica tanto los datos originales como el perfil resultante del plegado.
- Ajusta el perfil de pulso promedio utilizando modelos matemáticos.
- Compara los resultados de los ajustes para evaluar qué modelo describe mejor los datos.
## Modelos de ajuste de curvas
Actualmente, el código incluye dos modelos de ajuste:
- Modelo gaussiano.
- Modelo lorentziano.
El modelo final fue seleccionado en función del cálculo de chi-cuadrado (\(\chi^2\)). Sin embargo, es posible implementar funciones de ajuste adicionales en la sección de definición de funciones. Para ello, también sería necesario incorporar los cálculos de los parámetros correspondientes en la sección de procesamiento de datos.

Una posible mejora futura sería implementar un procedimiento automático de selección de modelos basado en el mismo criterio estadístico, que permita al código identificar y graficar la curva de mejor ajuste sin necesidad de seleccionarla manualmente.
## Archivos incluidos
- Análisis_de_curva_de_luz_de_púlsar_mediante_plegado_y_ajuste_de_modelos LaTeX.pdf: Informe final del proyecto.
- Análisis_de_curva_de_luz_de_púlsar_mediante_plegado_y_ajuste_de_modelos LaTeX.zip: Código fuente en LaTeX utilizado para elaborar el informe.
- PulsarCodeV1.py: Código fuente en Python utilizado para el procesamiento de datos, el plegado y el ajuste de curvas.
- README.md: Descripción y documentación del proyecto.
## Notas y limitaciones
- No se proporcionaron las unidades físicas de medición de los datos originales. Por lo tanto, los valores de flujo se expresan en unidades arbitrarias (u.a.).
- El análisis está configurado para procesar hasta 1.000 períodos, con 1.000 puntos por período.
- La implementación actual compara únicamente los modelos gaussiano y lorentziano.
Tecnologías utilizadas
- Python
- NumPy
- Matplotlib
- SciPy
- LaTeX

## Autor

Sebastián R. Navarro B.  
Physics Degree – Pontificia Universidad Católica de Valparaíso (PUCV)
