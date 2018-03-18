Los datos que estamos intentando convertir a formato abierto y manejable (r, archivo de texto plano, etc) son los contenidos en el archivo `.sav` (Archivo https://en.wikipedia.org/wiki/PSPP) de cualquiera de los barómetros del CIS ([ejemplo de barómetro, enero 2018](http://www.cis.es/cis/opencm/ES/1_encuestas/estudios/ver.jsp?estudio=14381)). Estos datos contienen las respuestas de las 2.400+ personas encuestadas.

## R

Se puede usar la librería Foreign de R para leer u narchivo .sav.
Ejemplos: https://datascienceplus.com/get-your-data-into-r/

Para leer un archivo .sav con R

``install.packages("foreign")``

``library(foreign)``

``df <- read.spss("DA3203.sav", use.value.label=TRUE, to.data.frame=TRUE)``
