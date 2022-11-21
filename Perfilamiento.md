## Profiler

Para las pruebas dado que no disponíamos de dispositivos físicos se hicieron con los emuladores dispuestos por Android Studio. Se usó el caso de la historia HU01: Consultar catálogo de álbumes. En esta historia la app va a consultar al backend por el listado de álbumes del coleccionista, se espera se descarguen la el listado y las imágenes de cada disco.

# Caso 1: Pixel 4 con el API versión 32

### Uso de CPU

<img width="1985" alt="Captura de pantalla 2022-11-20 a la(s) 21 08 18" src="https://user-images.githubusercontent.com/78032463/202934120-dd6db815-3ba1-407a-b02a-84f65395092d.png">

Se puede ver acá que en el punto más alto de la historia se llega a un uso de **19% de CPU**, además de que utilizan **39 Threads**

### Uso de Memoria

<img width="2240" alt="Captura de pantalla 2022-11-20 a la(s) 21 11 13" src="https://user-images.githubusercontent.com/78032463/202934261-8e51c17c-5a29-4fed-b7f8-271e97b45ab3.png">

Se observa que hay una carga de memoria al iniciar la app de **110.2 MB** donde las tres principales fuentes de consumo son 
- **54.3 MB** de memoria nativa, 
- **31.4 MB** en código y 
- **15.4 MB** de otras fuentes

<img width="170" alt="Captura de pantalla 2022-11-20 a la(s) 21 12 38" src="https://user-images.githubusercontent.com/78032463/202934337-a95cfdc4-788c-40b1-adba-6b0a3f2ef26b.png">

Luego de iniciar la aplicación el consumo baja, en el momento de ingresar a visualizar los álbumes esta ya ocupa un **total de 91.2 MB**

<img width="143" alt="Captura de pantalla 2022-11-20 a la(s) 21 17 46" src="https://user-images.githubusercontent.com/78032463/202934613-a3631293-78a6-44c3-85f0-9be263c3a489.png">

### Uso de Energía

Respecto al uso de energía, esta se mantuvo en un **consumo bajo**, mostrando un aumento al momento de iniciar la búsqueda de los álbumes.

<img width="2489" alt="Captura de pantalla 2022-11-20 a la(s) 21 19 46" src="https://user-images.githubusercontent.com/78032463/202934816-3487c998-5b79-46c6-be8a-8506dfcacbf6.png">

### Uso de Red

En este caso el punto máximo de uso de red ocurre como lo esperado al presionar el botón ver álbumes donde se llega a un uso de **12kbs** de datos recibidos y **1.6 kbs** de datos enviados.
<img width="2522" alt="Captura de pantalla 2022-11-20 a la(s) 21 27 15" src="https://user-images.githubusercontent.com/78032463/202935146-a73be0eb-f7db-4b1e-a3e3-97fc876c6970.png">

# Caso 2: Pixel 2 con el API versión 32

### Uso de CPU

En este caso se llegó ha un uso de CPU de un **20%** y **42 Threads** en comparación con Pixel 4 es un levemente superior el consumo.

<img width="1931" alt="Captura de pantalla 2022-11-20 a la(s) 22 17 02" src="https://user-images.githubusercontent.com/78032463/202938504-2c928776-4618-4dc2-be7c-75498c074176.png">

### Uso de Memoria

<img width="1508" alt="Captura de pantalla 2022-11-20 a la(s) 22 21 29" src="https://user-images.githubusercontent.com/78032463/202938780-704c2f44-82c4-483f-bb4f-7156a4daf894.png">

Se observa que hay una carga de memoria al iniciar la app de **124.5 MB** donde las tres principales fuentes de consumo son 

- **53.7 MB** de memoria nativa, 
- **48.5 MB** en código y 
- **13.2 MB** de otras fuentes

Luego de iniciar la aplicación el consumo baja, en el momento de ingresar a visualizar los álbumes esta ya ocupa un **total de 105.7 MB**

Es superior a lo visto en el caso de Pixel 4.

### Uso de Energía

Respecto al uso de energía, esta se mantuvo en un **consumo bajo**, mostrando un aumento al momento de iniciar la búsqueda de los álbumes.

<img width="2325" alt="Captura de pantalla 2022-11-20 a la(s) 22 27 08" src="https://user-images.githubusercontent.com/78032463/202939975-079b531f-fbe2-45ec-b476-c3e348b10b8c.png">

### Uso de Red

En este caso el punto máximo de uso de red ocurre como lo esperado al presionar el botón ver álbumes donde se llega a un uso de **25.1kbs** de datos recibidos y **2.6 kbs** de datos enviados.

<img width="2521" alt="Captura de pantalla 2022-11-20 a la(s) 22 35 41" src="https://user-images.githubusercontent.com/78032463/202942638-6b3b1049-9c9c-4305-9fc5-98e42e2379d3.png">

# Caso 3: Pixel 6 con el API versión 31

### Uso de CPU

Acá se puede ver que en el punto más alto de la historia se llega a un uso de **24% de CPU**, además de que utilizan **43 Threads**

<img width="1857" alt="Captura de pantalla 2022-11-20 a la(s) 22 46 39" src="https://user-images.githubusercontent.com/78032463/202943619-6aca2bb2-1b77-43ca-b0a9-78c5cae23627.png">

### Uso de Memoria

Se observa que hay una carga de memoria al iniciar la app de **123.3 MB** donde las tres principales fuentes de consumo son 

- **55.5 MB** de memoria nativa, 
- **42.8 MB** en código y 
- **15.8 MB** de otras fuentes

<img width="1498" alt="Captura de pantalla 2022-11-20 a la(s) 22 50 25" src="https://user-images.githubusercontent.com/78032463/202943874-6b48af20-5942-421c-bdde-d084783401f0.png">

Luego de iniciar la aplicación el consumo baja, en el momento de ingresar a visualizar los álbumes esta ya ocupa un **total de 99.3 MB**

Es superior a lo visto en el caso de Pixel 4 pero menor a Pixel 2.

### Uso de Energía

Respecto al uso de energía, esta se mantuvo en un **consumo bajo**, mostrando un aumento al momento de iniciar la búsqueda de los álbumes.

<img width="2322" alt="Captura de pantalla 2022-11-20 a la(s) 22 53 31" src="https://user-images.githubusercontent.com/78032463/202944163-02b53fbd-6fec-48fd-b650-aa103d76332c.png">

### Uso de Red

En este caso el punto máximo de uso de red ocurre como lo esperado al presionar el botón ver álbumes donde se llega a un uso de **249.8kbs** de datos recibidos y **6.4 kbs** de datos enviados.

<img width="2518" alt="Captura de pantalla 2022-11-20 a la(s) 22 56 45" src="https://user-images.githubusercontent.com/78032463/202944528-22196462-7d51-46bb-bcdd-66a900ba28a8.png">

En este último caso se puede ver que hubieron otros 2 threads que entraron en acción a descargar imágenes, cosa que no sucedió en los emuladores anteriores. Puede deberse al uso de un API distinto, lamentablemente no estaba disponible el API 32.

En resumen se puede destacar lo variable que son los resultados pese a estar ejecutando la misma versión del código fuente, sólo variando los emuladores de distintos modelos de Pixel. Lo que demuestra lo complejo que puede ser mantener una app de calidad para todo los usuarios que la descargan.
