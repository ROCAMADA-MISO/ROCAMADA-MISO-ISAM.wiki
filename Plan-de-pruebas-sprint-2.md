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

# Plan de Pruebas Sprint 1

- [HU01] Desde el `home` dar clic al botón `álbumes`. **Resultado Esperado**: Acceder a la página Lista de álbumes y visualizar el listado de álbumes disponibles desde el backend.

- [HU01] Al presionar en `flecha volver` desde la lista de álbumes. **Resultado Esperado**: Volver al Home.

- [HU03] Desde el `home` dar clic al botón `músicos`. **Resultado Esperado**: Acceder a la página Lista de músicos y visualizar el listado de músicos disponibles desde el backend.

- [HU03] Desde el `home` dar clic al botón `bandas`. **Resultado Esperado**: Acceder a la página Lista de bandas y visualizar el listado de músicos disponibles desde el backend.

- [HU03] Al presionar en `flecha volver` desde la lista de músicos. **Resultado Esperado**: Volver al Home.

- [HU13] Desde el `home` dar clic al botón `crear premio`. **Resultado Esperado**: Acceder a la página Lista de premios y visualizar el listado de premios disponibles desde el backend.

- [HU13] Desde `crear premio`, al ingresar la información de los campos Organización, Nombre y Descripción se podrá presionar el `botón guardar`. **Resultado Esperado**: Se guarda correctamente el nuevo registro.

- [HU13] Al presionar en `flecha volver` desde la lista de premios. **Resultado Esperado**: Volver al Home.


# Resultados Test con Espresso y JUnit4

Se ejecutaron con éxito las pruebas E2E del plan de pruebas propuesto

<p align="center">
<img width="565" alt="Resultados Android Studio" src="https://user-images.githubusercontent.com/78032463/200226730-8aea3ffb-9244-4a91-b09b-d73881343344.png">

<img width="1944" alt="HTML resultados" src="https://user-images.githubusercontent.com/78032463/200226763-04e595d0-28d7-43c2-84dd-152db97e63fe.png">
</p>

[Resultados en HTML](https://uniandes-my.sharepoint.com/:u:/g/personal/w_parrav_uniandes_edu_co/Eac2iULXTQtNgeDiX19Q2uIBKSyt3I8xFwYim16ux2QTlg?e=7mCB7m)


