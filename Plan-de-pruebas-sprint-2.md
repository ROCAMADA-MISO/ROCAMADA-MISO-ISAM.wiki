El presente documento presenta un plan de pruebas del Sprint 2 sobre la aplicación Vinilos


# Objetivos
 * Garantizar el correcto funcionamiento de la aplicación implementando pruebas
 * Soportar cada historia con al menos un tests e2e
 


# Metodología
Se usará la herramienta Espresso para evaluar cada vista de la aplicación. Se realizará una prueba por historia durante el sprint

| Identificador          | Nombre       | Descripción     | Ptos | Tareas |Responsable|
|------------------------|--------------|-----------------|-------------|-------------|-------------|
| HU02 | Consultar la información detallada de álbum  | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre el  | 5 | [Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/4) | @Roberto-Parra|
| HU04 | Consultar información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre el |3|[Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/6) | @DaniCastel |
| HU07 | Crear un álbum | Como coleccionista quiero crear un álbum para poder verlo en el listado de álbums |2|[Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/7) | @manuelfel12 |


# Entorno de pruebas

Las pruebas se ejecutarán en los siguientes ambientes de desarrollo

1. Máquina con Sistema operativo Ubuntu Ubuntu 22.04.1 LTS AMD Ryzen 7 3700X 8-Core Processor, 32GB RAM
2. Máquina con Sistema operativo Ubuntu Ubuntu 22.04.1 LTS Procesador i9 12900k, 32GB RAM
3. Máquina con Sistema operativo Mac Os Ventura 13.0 Procesador M1 Max, 32GB RAM 
4. Máquina con Sistema operativo Windows 10 Enterprise Procesador i7 5500U CPU, 16GB RAM

# Plan de Pruebas Sprint 2

## HU02 Consultar la información detallada de álbum

- Desde el `home` dar clic al botón `álbumes`. 
- Elegir un álbum del listado
- El detalle del álbum debe ser visualizado

**Resultado Esperado**: Acceder a la página Lista de álbumes y visualizar el listado de álbumes disponibles desde el backend.


## HU04  Consultar información detallada de un artista

### Escenario 1

- Desde el `home` dar clic al botón `Músicos`. 
- Elegir un músico del listado
- El detalle del músico debe ser visualizado en una nueva vista

**Resultado Esperado**: Acceder a la página de detalle de un músico la cual trae el detalle de un músico desde el backend.


### Escenario 2

- Desde el `home` dar clic al botón `Bandas`. 
- Elegir una banda del listado
- El detalle de la banda debe ser visualizado en una nueva vista

**Resultado Esperado**: Acceder a la página de detalle de una banda la cual trae el detalle de una banda desde el backend.


## HU07  Crear un álbum

### Escenario 1

- Desde el `home` dar clic al botón `Álbums`.
- Desde la ventana de `listar Álbumes`, dar clic en el boton ´Crear Álbum´
- Diligenciar el campo ´Nombre´
- Diligenciar el campo ´Cover´
- Diligenciar el campo ´Fecha de salida´
- Diligenciar el campo ´Descripción´
- Diligenciar el campo ´Género´
- Diligenciar el campo ´Record Label´
- Dar clic en el boton ´Crear Álbum´
- Regresar a la intefaz de listado de Álbumes

# Resultados Test con Espresso y JUnit4



Se ejecutaron las pruebas end to end y estos fueron los resultados:

Se ha grabado un video de la ejecución de todas las pruebas para mostrar el correcto funcionamiento
https://youtu.be/e2mT4vdPzrU?t=24

**Nota:** Debido a que el backend de la aplicación está desplegado en heroku, éste puede tardar unos segundos en responder el primer llamado (ocurre cuando no se ha usado el backend por unas horas)

En la siguiente imágen se puede ver la ejecución exitosa de cada prueba
![image (2)](https://user-images.githubusercontent.com/20801879/202914435-c9871610-bc33-4826-b205-88e1485c03fe.png)




