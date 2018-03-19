Los datos que estamos intentando convertir a formato abierto y manejable (r, archivo de texto plano, etc) son los contenidos en el archivo `.sav` (Archivo https://en.wikipedia.org/wiki/PSPP) de cualquiera de los barómetros del CIS ([ejemplo de barómetro, enero 2018](http://www.cis.es/cis/opencm/ES/1_encuestas/estudios/ver.jsp?estudio=14381)). Estos datos contienen las respuestas de las 2.400+ personas encuestadas.

## R

Se puede usar la librería Foreign de R para leer u narchivo .sav.
Ejemplos: https://datascienceplus.com/get-your-data-into-r/

### Leer un archivo .sav de PSPP con R

```
install.packages("foreign")
library(foreign)
df <- read.spss("DA3203.sav", use.value.label=TRUE, to.data.frame=TRUE)
```
### ¿Cómo segmentar las respuestas por comunidad autónoma?

Creamos un data frame con los etiquetados en la variable comunidad autónoma (CCAA), por ejemplo:

```
euskadi <- df[df$CCAA=="País Vasco",]
```

Para ver cuántas personas contestaron en primer lugar qué problemas a la pregunta de los "Tres problemas principales que existen actualmente en España" podemos usar `table` y la variable `P701`:

`table(euskadi$P701)`

Resultado:
```
El paro: 56
La corrupción y el fraude: 21
...
La educación: 1
```



# Otros / Cajón de sastre

Esta página del CIS muestra el porcentaje de usuarios que respondieron cierto tema a la pregunta de los "Tres problemas principales que existen actualmente en España": http://www.cis.es/cis/export/sites/default/-Archivos/Indicadores/documentos_html/TresProblemas.html

En el barómetro de enero 2018, el 6,8% de encuestados que respondieron "La educación" en una de sus tres respuestas se calcularía así con R:

```
(nrow(df[df$P701=="La educación",]) +    # total de encuestados responden en primer lugar "La educación"
    nrow(df[df$P702=="La educación",]) + # total en 2º lugar
    nrow(df[df$P703=="La educación",])   # total en tercer lugar
) / nrow(df)*100                          # dividido por el total de encuestados
```

El resultado es:

`[1] 6.822769`


