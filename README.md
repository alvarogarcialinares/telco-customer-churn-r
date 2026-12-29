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

El archivo que recibí en Davante (`555173.csv`) coincide con [Telco Customer Churn de IBM Labs](https://github.com/IBM-Labs/telco-customer-churn-on-icp4d/blob/d5371f5d83a446ad5673cbcca3b814b926491f8a/data/Telco-Customer-Churn.csv). La comparación de ambos archivos confirmó que solo cambia el formato de los saltos de línea. Se conservan las 7.043 filas, las 21 columnas y el orden original, importante para reproducir la separación entre entrenamiento y prueba.

[IBM describe esta muestra](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113) como un caso de una compañía ficticia de telecomunicaciones. El análisis excluye los identificadores y descarta 11 filas incompletas.

1. Exploración de las distribuciones y de las diferencias entre clientes que permanecen y clientes que se dan de baja.
2. Regresión lineal para estimar la cuota mensual. La raíz del error cuadrático medio (RMSE) fue de 1,04.
3. Regresión logística para predecir la baja. Comparación del modelo completo con otro basado en contrato, antigüedad y servicio de internet.
4. Simulación de campañas con el modelo completo. Se usaron las primeras 5.000 filas completas para entrenar y las 2.032 restantes para evaluar.

Con el umbral 0,5, el modelo completo detectó 294 de las 552 bajas (53,3 % de sensibilidad). Clasificó correctamente al 80,2 % de los clientes, pero dejó fuera a 258 que se dieron de baja.

## Alcance

Los importes representan pérdidas evitadas bajo supuestos de aceptación, sin ingresos observados de una campaña real. Se eligieron los umbrales sobre la misma muestra usada para informar del resultado. Para aplicar esta estrategia, reservaría otra muestra para la prueba final y mediría el efecto de la oferta con un grupo de control.

## Cómo consultar y reproducir el análisis

Para leer el informe sin instalar R, descarga `docs/telco.html` y ábrelo en el navegador. Para regenerarlo, abre la carpeta raíz del proyecto en RStudio con R y Pandoc disponibles. Ejecuta este bloque en la consola. La descarga usa una versión fija de IBM Labs y solo se realiza si falta el archivo. También puedes [descargar el CSV manualmente](https://raw.githubusercontent.com/IBM-Labs/telco-customer-churn-on-icp4d/d5371f5d83a446ad5673cbcca3b814b926491f8a/data/Telco-Customer-Churn.csv) y guardarlo como `data/telco.csv`.

```r
install.packages(c("rmarkdown", "knitr", "ggplot2", "dplyr", "GGally", "bookdown", "flextable"))

dir.create("data", showWarnings = FALSE)
archivo <- "data/telco.csv"
if (!file.exists(archivo)) {
  url <- "https://raw.githubusercontent.com/IBM-Labs/telco-customer-churn-on-icp4d/d5371f5d83a446ad5673cbcca3b814b926491f8a/data/Telco-Customer-Churn.csv"
  download.file(url, archivo, mode = "wb")
}

# Comprobar el archivo sin modificarlo. Se admiten saltos de línea LF y CRLF.
lineas <- readLines(archivo, warn = FALSE)
temporal <- tempfile()
writeBin(charToRaw(paste0(paste(lineas, collapse = "\n"), "\n")), temporal)
coincide <- unname(tools::md5sum(temporal)) == "3b0bfab28a8101b4e4fdd08025a5c235"
unlink(temporal)
if (!isTRUE(coincide)) stop("Revisa data/telco.csv antes de continuar. No coincide con la versión de referencia.")

rmarkdown::render("telco.Rmd", output_dir = "docs", encoding = "UTF-8")
```

## Entorno de reproducción verificado

El [informe HTML](docs/telco.html) se generó desde `telco.Rmd` con **R 4.2.3** y **RStudio 2024.09.1+394** en macOS Catalina (Intel), tras descargar el CSV de IBM Labs y comprobar su contenido.

| Paquete | Versión probada |
|---|---|
| rmarkdown | 2.29 |
| knitr | 1.48 |
| ggplot2 | 3.5.1 |
| dplyr | 1.1.4 |
| GGally | 2.2.1 |
| bookdown | 0.42 |
| flextable | 0.9.7 |

La instalación estándar con `install.packages()` puede obtener versiones distintas. Si ya tienes estas versiones, puedes omitir la instalación.

Se verificaron las matrices y las tasas de clasificación de los 11 umbrales frente al [CSV de referencia](results/umbrales.csv). El código corregido calcula las tasas en cada iteración. Los 22 resultados económicos coinciden con la entrega original.

**Álvaro García Linares** · Máster en Big Data y Business Intelligence · Davante / MasterD
