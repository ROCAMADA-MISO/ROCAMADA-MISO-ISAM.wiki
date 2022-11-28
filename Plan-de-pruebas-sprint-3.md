El presente documento presenta un plan de pruebas del Sprint 3 sobre la aplicación Vinilos


# Objetivos
 * Garantizar el correcto funcionamiento de la aplicación implementando pruebas
 * Soportar cada historia con al menos un tests e2e
 


# Metodología
Se usará la herramienta Espresso para evaluar cada vista de la aplicación. Se realizará una prueba por historia durante el sprint

| Identificador          | Nombre       | Descripción     | Ptos | Tareas |Responsable|
|------------------------|--------------|-----------------|-------------|-------------|-------------|
| HU09 | Consultar la información detallada de álbum  | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre el  | 5 | [Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/9) | @manuelfel12|
| HU15 | Consultar información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre el |3|[Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/15) | @DaniCastel |



# Entorno de pruebas

Las pruebas se ejecutarán en los siguientes ambientes de desarrollo

1. Máquina con Sistema operativo Ubuntu Ubuntu 22.04.1 LTS AMD Ryzen 7 3700X 8-Core Processor, 32GB RAM
2. Máquina con Sistema operativo Ubuntu Ubuntu 22.04.1 LTS Procesador i9 12900k, 32GB RAM
3. Máquina con Sistema operativo Mac Os Ventura 13.0 Procesador M1 Max, 32GB RAM 
4. Máquina con Sistema operativo Windows 10 Enterprise Procesador i7 5500U CPU, 16GB RAM

# Plan de Pruebas Sprint 3


## HU09  Agregar comentario al Álbum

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
