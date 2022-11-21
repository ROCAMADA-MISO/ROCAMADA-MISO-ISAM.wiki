## Profiler

Para las pruebas dado que no disponíamos de dispositivos físicos se hicieron con los emuladores dispuestos por Android Studio.

Prueba usando el emulador de Pixel 4 con el API versión 32, para la historia HU01 [Consultar catálogo de álbumes]. En esta historia la app va a consultar al backend por el listado de álbumes del coleccionista, se espera se descarguen la el listado y las imágenes de cada disco.

### Uso de CPU

<img width="1985" alt="Captura de pantalla 2022-11-20 a la(s) 21 08 18" src="https://user-images.githubusercontent.com/78032463/202934120-dd6db815-3ba1-407a-b02a-84f65395092d.png">

Se puede ver acá que en el pick de la historia se llega a un uso de 19% de CPU, además de que utilizan 39 thread

### Uso de Memoria

<img width="2240" alt="Captura de pantalla 2022-11-20 a la(s) 21 11 13" src="https://user-images.githubusercontent.com/78032463/202934261-8e51c17c-5a29-4fed-b7f8-271e97b45ab3.png">

