### Level of traffic accident in Medellín, Colombia

Problem:

The city of Medellín, Colombia has a great challenge and that is to reduce the level of pedestrian traffic accidents to give a better quality of life to its population. To make this possible, it is necessary to determine which places are close to the number of cases of traffic accidents. In this way, it is possible to agree with the places of interest analyzed to carry out campaigns of understanding in accidents and to carry out more rigorous security controls.

Data:

Depending on the problem, the following factors should be determined:

1. First, find the coordinates where traffic accidents occur in the city of Medellín. For this, I will use the open data source of the city hall of Medellin published on its government page. https://geomedellin-m-medellin.opendata.arcgis.com/datasets/accidentalidad-georreferenciada-2019/data

The data contains the following fields that are crucial to perform the analysis: 

- OBJECTID
- RADICADO
- FECHA
- HORA
- DIA
- PERIODO
- CLASE
- DIRECCION
- DIRECCION_ENC
- CBML
- TIPO_GEOCOD
- GRAVEDAD
- BARRIO
- COMUNA
- DISENO
- DIA_NOMBRE
- MES
- MES_NOMBRE
- X
- Y


2. Second, determining the location of the highest accident rate, it is necessary to identify the points of interest closest to where the accidents happen, for this I will use the service obtained from the Foursquare API.