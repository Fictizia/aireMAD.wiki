### Información importante

El proyecto puede sufrir variaciones, la mejor forma de enterarse de los cambios es suscribirse a los issues y esta wiki. 

### Estaciones

**Actualización:** A demanda

**Fuente:**

Se crea manualmente partiendo de:
- [Estaciones de calidad del aire](https://github.com/Fictizia/aireMAD/blob/master/datasets/UbicacionEstacionesRedContaminacion.pdf)
- [Arganzuela (Polen)](https://github.com/Fictizia/aireMAD/blob/master/datasets/olen_arganzuela.pdf)
- [Ciudad Universitaria (Polen)](https://github.com/Fictizia/aireMAD/blob/master/datasets/olen_ciudad_universitaria.pdf)
- [Barrio Salamanca (Polen)](https://github.com/Fictizia/aireMAD/blob/master/datasets/polen_salamanca.pdf)

**Ruta API:** [/station/{id}](https://github.com/Fictizia/aireMAD/wiki/API#stationid)

### Polución

**Actualización:** Cada hora

**Fuente:**

Se adapta partiendo de:
- [Dataset del ayuntamiento de Madrid (ultima actualización disponible)](http://www.mambiente.munimadrid.es/opendata/horario.txt)

Se interpreta con:
- [Interpretación de los datos (versión 2015)](http://datos.madrid.es/FWProjects/egob/contenidos/datasets/ficheros/MedioAmbiente_CalidadAire/Interpretacion_datos_horarios_diarios.pdf)
- [Interpretación de los datos (versión 2017)](http://datos.madrid.es/FWProjects/egob/contenidos/datasets/ficheros/Interprete_ficheros_%20calidad_%20del_%20aire_global.pdf)

**Ruta API:** [/pollution/{id}](https://github.com/Fictizia/aireMAD/wiki/API#pollutionid)


### Meteorología

**Actualización:** Cada 2 horas

**Fuente:** [OpenWeatherMap](https://openweathermap.org/api)

**Ruta API:** [/pollution/{id}](https://github.com/Fictizia/aireMAD/wiki/API#weatherid)

### Polen

**Actualización:** A diario (días laborables)

**Fuente:**

Se crea partiendo de:
- [Arganzuela](http://gestiona.madrid.org/geoserver/wms?SERVICE=WMS&VERSION=1.1.1&REQUEST=GetFeatureInfo&LAYERS=SPOL_V_CAPTADORES_GIS&QUERY_LAYERS=SPOL_V_CAPTADORES_GIS&STYLES=&BBOX=365560.97254%2C4415910.465472%2C495339.02746%2C4558089.534528&FEATURE_COUNT=50&HEIGHT=493&WIDTH=450&FORMAT=image%2Fpng&INFO_FORMAT=application%2Fjson&SRS=EPSG%3A23030&X=262&Y=296)
- [Ciudad Universitaria](http://gestiona.madrid.org/geoserver/wms?SERVICE=WMS&VERSION=1.1.1&REQUEST=GetFeatureInfo&LAYERS=SPOL_V_CAPTADORES_GIS&QUERY_LAYERS=SPOL_V_CAPTADORES_GIS&STYLES=&BBOX=365560.97254%2C4415910.465472%2C495339.02746%2C4558089.534528&FEATURE_COUNT=50&HEIGHT=493&WIDTH=450&FORMAT=image%2Fpng&INFO_FORMAT=application%2Fjson&SRS=EPSG%3A23030&X=248&Y=284)
- [Barrio Salamanca](http://gestiona.madrid.org/geoserver/wms?SERVICE=WMS&VERSION=1.1.1&REQUEST=GetFeatureInfo&LAYERS=SPOL_V_CAPTADORES_GIS&QUERY_LAYERS=SPOL_V_CAPTADORES_GIS&STYLES=&BBOX=365560.97254%2C4415910.465472%2C495339.02746%2C4558089.534528&FEATURE_COUNT=50&HEIGHT=493&WIDTH=450&FORMAT=image%2Fpng&INFO_FORMAT=application%2Fjson&SRS=EPSG%3A23030&X=266&Y=282)

**Ruta API:** [/pollen/{id}](https://github.com/Fictizia/aireMAD/wiki/API#pollenid)


### Contaminación acústica

**Actualización:** Cada día

**Fuente:**

Se adapta partiendo de:
- [Dataset del ayuntamiento de Madrid (ultima actualización disponible)](http://datos.madrid.es/egob/catalogo/215885-0-contaminacion-ruido.txt)

Se interpreta con:
- [Interpretación de los datos (versión última)](http://datos.madrid.es/FWProjects/egob/contenidos/datasets/ficheros/MedioAmbiente_ContaminacionAcustica/INTERPRETE%20DE%20ARCHIVO%20DE%20DATOS%20DIARIOS%20RUIDOS%20v.2.pdf)

**Ruta API:** [/acustic/{id}](https://github.com/Fictizia/aireMAD/wiki/API#acusticid)

### Gripe

**Actualización:** Semanal

**Fuente:**

Se crea partiendo de:
- [isciii (scraping)](http://vgripe.isciii.es/gripe/PresentarHomeInformes.do)

**Ruta API:** [/flu](https://github.com/Fictizia/aireMAD/wiki/API#flu)