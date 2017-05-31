## Historia de Aire Madrid

![img](https://camo.githubusercontent.com/91da8e2a5598387034a030145f1d1941d26e2d08/687474703a2f2f616972656d61647269642e6865726f6b756170702e636f6d2f2f696d672f616972656d61647269645f636170747572612e706e67)

Aire Madrid empieza a desarrollarse el 19 de Julio de 2015 como una web de consumo personal, en Diciembre de 2015 pasa a convertirse a una aplicación web que permite la reutilización de la información por otros usuarios a través de una API. 

### Objetivo original:
El objetivo de esta web era mostrar los datos que ofrece el [Ayuntamiento de Madrid](http://www.madrid.es/portal/site/munimadrid) a través de su [portal de datos abiertos](http://datos.madrid.es/portal/site/egob) sobre la [calidad del aire en tiempo real](http://datos.madrid.es/sites/v/index.jsp?vgnextoid=41e01e007c9db410VgnVCM2000000c205a0aRCRD&vgnextchannel=374512b9ace9f310VgnVCM100000171f5a0aRCRD) de una manera fácil y comprensible por un usuario no técnico.

**Obtención de datos:**

Los datos en los que se basa esta aplicación son obtenidos directamente de un archivo txt que se actualiza cada hora. Podéis consultar la última versión oficial en [este link](http://datos.madrid.es/egob/catalogo/212531-7916318-calidad-aire-tiempo-real.txt)

**Análisis y enriquecimiento de datos:**

Los datos en el estado original no son de gran utilidad para el público en general, por ello, [Ulises Gascón](https://github.com/UlisesGascon) creó que a [este script para Nodejs]() que descarga la información y se enriquece de manera transparente siguiendo los pasos facilitados por esta [guía oficial](http://datos.madrid.es/FWProjects/egob/contenidos/datasets/ficheros/Interprete%20para%20horarios%20tiempo%20real.pdf) del ayuntamiento de Madrid.

Una vez los datos están listos, cada hora se suben a [Firebase](https://www.firebase.com/).

**Lectura de datos:**

Los datos de la base de datos son descargados y se muestran al público dividiéndose en índice(datos media de la red) y estaciones.

### Versiones

**[V1 (Julio 2015)](https://github.com/UlisesGascon/Aire-Madrid/releases/tag/1.0.0)**

![Arquitectura](https://s3.amazonaws.com/media-p.slid.es/uploads/479298/images/3799133/stack-v1.png)

Bugs:
- Función para archivar los datos del día
- Función para eliminar todos los datos de Firebase el primer lunes de cada mes a la 9:47

Features:

Gracias a la actualización por parte del Ayuntamiento de la documentación adjunta a los datos

- Radiación Solar y Precipitación añadidos a la Media de la Red.
- Precipitación añadida a Plaza España.
- Precipitación añadida a Ramón y Cajal.
- Precipitación añadida a Arturo Soria.
- Precipitación añadida a Farolillo.
- Radiación Solar y Precipitación añadidos a la Casa de Campo.
- Precipitación añadida a Moratalaz.
- Precipitación añadida a Cuatro Caminos.
- Precipitación añadida a Barrio del Pilar.
- Precipitación añadida a Vallecas.
- Precipitación añadida a Ensanche de Vallecas.
- Precipitación añadida a Plaza Fernández Ladreda.
- Radiación Solar y Precipitación añadidos al Parque Juan Carlos I.


**[V2 (Finales 2015)](https://github.com/UlisesGascon/Aire-Madrid/releases/tag/2.0.0)**

Bugs:
- Migración de RaspberryPi a Heroku.
- Lectura de datos en Firebase
- Enriquecimiento de datos
- Refactorización de las tareas programadas

Features:
- API REST incluida
- Control de Rutas con Express
- Renderización de contenidos usando Jade
- Nueva lógica para la gestión del tiempo
- Migración de CartoDB a GMaps
- Geolocalización
- Nueva lógica para la lectura/almacenaje de los parámetros y valores de cada estación
- Características de las estaciones añadidas a Firebase


### Curiosidades

**Arquitectura alternativa**

Todo el backend se ejecutaba (descargar, enriquecimiento y subida de datos a Firebase) [desde una Raspberry Pi dentro de un grifo de Murphy's](https://twitter.com/kom_256/status/625895707845771264). Desde la versión Beta hasta la 1.0.4

![arq.](http://airemadrid.herokuapp.com/img/server.png)

## Historia de AireMAD

[![under construction](http://wikiclipart.com/wp-content/uploads/2016/11/Under-construction-clip-art-kiaavto.jpg)](http://wikiclipart.com/under-construction-clipart_14110/)