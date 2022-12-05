## Profiler

Para las pruebas se hizo uso de una tablet Samsung Galaxy Tab A7 Lite, respecto a pruebas anteriores se nota la mejora en el rendimiento al usar un dispositivo real. Se usó el caso de la historia HU01: Consultar catálogo de álbumes. En esta historia la app va a consultar al backend por el listado de álbumes del coleccionista, se espera se descarguen la el listado y las imágenes de cada disco.

### Uso de CPU

<img width="2004" alt="Captura de pantalla 2022-12-05 a la(s) 00 59 09" src="https://user-images.githubusercontent.com/78032463/205546419-6b920b8c-e3a4-4204-9b67-d151a8a4273f.png">

Se puede ver acá que en el punto más alto de la historia se llega a un uso de **22% de CPU**, además de que utilizan **43 Threads**

### Uso de Memoria

<img width="2004" alt="Captura de pantalla 2022-12-05 a la(s) 01 00 48" src="https://user-images.githubusercontent.com/78032463/205546606-726555bc-e98c-456e-9bab-c4e1c2c55f9f.png">

Se observa que hay una carga de memoria al iniciar la app de 95.4 MB donde las tres principales fuentes de consumo son

31.8 MB en código 
18.6 MB de memoria nativa y
15.1 MB de otras fuentes

### Uso de Energía

Respecto al uso de energía, esta se inicio bajo pero al momento de iniciar la búsqueda de los álbumes subió sobre la media, para luego mantenerse bajo el consumo.

<img width="2004" alt="Captura de pantalla 2022-12-05 a la(s) 01 04 08" src="https://user-images.githubusercontent.com/78032463/205547139-b451eed9-fda0-4f71-ae7a-9d5461325bdb.png">

### Uso de Red

En este caso el punto máximo de uso de red ocurre como lo esperado al presionar el botón ver álbumes donde se llega a un uso de **0.8kbs** de datos recibidos y **0.1 kbs** de datos enviados.

<img width="2004" alt="Captura de pantalla 2022-12-05 a la(s) 01 12 42" src="https://user-images.githubusercontent.com/78032463/205547991-6d8ca7ee-3e29-44bd-9663-460b3a51e911.png">

