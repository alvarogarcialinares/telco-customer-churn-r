# Telco Customer Churn | Retención de clientes con R

**¿A qué clientes conviene ofrecer un incentivo para evitar que se den de baja?** En esta simulación, duplicar la probabilidad de aceptación del 40 % al 80 % apenas compensa el coste de ofrecer un teléfono más caro. El mejor resultado corresponde al incentivo de menor coste.

[Análisis en R Markdown](telco.Rmd) · [Informe HTML](docs/telco.html) · [Resultados por umbral](results/umbrales.csv)

## Decisión de campaña

El modelo estima la probabilidad de baja de cada cliente. La campaña selecciona a quienes superan un umbral de riesgo. Evalué 11 umbrales, de 0 a 1 en pasos de 0,1. El escenario sin campaña supone una pérdida de 276.000 unidades monetarias por 552 bajas.

| Escenario | Coste del teléfono | Aceptación | Mejor umbral probado | Clientes seleccionados | Resultado con campaña | Mejora frente a no actuar |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 200 | 40 % | 0,5 | 439 | −252.320 | **23.680** |
| 2 | 400 | 80 % | 0,8 | 27 | −275.040 | **960** |

En el primer escenario, 294 de los 439 clientes seleccionados se dieron de baja en los datos observados. Los otros 145 habrían recibido una oferta pese a permanecer. En el segundo, el mayor coste del incentivo hace que resulte preferible restringir las ofertas a un grupo mucho menor.

La mejora estimada equivale a la tasa de aceptación multiplicada por la diferencia entre el valor recuperable de las bajas detectadas y el coste de los incentivos para todos los seleccionados. Se asigna un valor de 500 a cada baja evitada.

## Datos y análisis

El archivo académico original, `555173.csv`, contiene 7.043 filas y 21 columnas. Los registros individuales se mantienen fuera del repositorio. El análisis excluye los identificadores y descarta 11 filas incompletas.

1. Exploración de las distribuciones y de las diferencias entre clientes que permanecen y clientes que se dan de baja.
2. Regresión lineal para estimar la cuota mensual. La raíz del error cuadrático medio (RMSE) fue de 1,04.
3. Regresión logística para predecir la baja. Comparación del modelo completo con otro basado en contrato, antigüedad y servicio de internet.
4. Simulación de campañas con el modelo completo. Se usaron las primeras 5.000 filas completas para entrenar y las 2.032 restantes para evaluar.

Con el umbral 0,5, el modelo completo detectó 294 de las 552 bajas (53,3 % de sensibilidad). Clasificó correctamente al 80,2 % de los clientes, pero dejó fuera a 258 que se dieron de baja.

## Alcance

Los importes representan pérdidas evitadas bajo supuestos de aceptación, sin ingresos observados de una campaña real. Se eligieron los umbrales sobre la misma muestra usada para informar del resultado. Para aplicar esta estrategia, reservaría otra muestra para la prueba final y mediría el efecto de la oferta con un grupo de control.

## Cómo consultar y reproducir el análisis

Para leer el informe sin instalar R, descarga `docs/telco.html` y ábrelo en el navegador. Para regenerarlo, crea la carpeta `data` y guarda una copia local de `555173.csv` como `data/telco.csv`, conservando el orden de las filas y las cabeceras. Después abre la carpeta del proyecto en RStudio con R y Pandoc disponibles y ejecuta lo siguiente en la consola.

```r
install.packages(c("rmarkdown", "knitr", "ggplot2", "dplyr", "GGally", "bookdown", "flextable"))
rmarkdown::render("telco.Rmd", output_dir = "docs", encoding = "UTF-8")
```

El HTML incluido procede de la entrega académica. En esta edición se ajustó la ruta de datos y se recalcularon las tasas de cada umbral a partir de sus matrices de confusión. La versión inicial repetía las tasas de un único umbral. Los 22 resultados económicos coinciden con la entrega original. El CSV de resultados es una exportación de referencia.

**Álvaro García Linares** · Máster en Big Data y Business Intelligence · Davante / MasterD
