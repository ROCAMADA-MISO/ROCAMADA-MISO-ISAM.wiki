El presente documento presenta un plan de pruebas sobre la aplicación Vinilos


# Objetivos
 * Garantizar el correcto funcionamiento de la aplicación implementando pruebas



# Metodología
Se usará la herramienta Espresso para evaluar cada vista de la aplicación. Se realizará una prueba por historia durante el sprint

| Identificador          | Nombre       | Descripción     | Ptos | Tareas |Responsable|
|------------------------|--------------|-----------------|-------------|-------------|-------------|
| [HU01] |Consultar catálogo de álbumes  | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan   | 2| [Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/3) | @Roberto-Parra|
| [HU03] |Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan  |2|[Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/5) | @DaniCastel |
| [HU13] |Crear premios  | Como coleccionista quiero crear nuevos premios para asociarlos a los artistas  |1|[Detalle](https://github.com/ROCAMADA-MISO/ROCAMADA-MISO-ISAM/issues/1) | @casc3798|


# Entorno de pruebas

Las pruebas se ejecutarán en los siguientes ambientes de desarrollo

1. Máquina con Sistema operativo Ubuntu Ubuntu 22.04.1 LTS AMD Ryzen 7 3700X 8-Core Processor, 32GB RAM
2. Máquina con Sistema operativo Ubuntu Ubuntu 22.04.1 LTS Procesador i9 12900k, 32GB RAM
3. Máquina con Sistema operativo Mac Os Ventura 13.0 Procesador M1 Max, 32GB RAM 
4. Máquina con Sistema operativo Windows 10 Enterprise Procesador i7 5500U CPU, 16GB RAM

# Plan de Pruebas

- [HU01] Se espera al ingresar al home tener acceso a la grilla de álbums, al dar click sobre un álbum se puede acceder al detalle del álbum.
- [HU01] Al presionar en ver todos en la sección de Álbumes se accederá a la ventana que muestra la lista de todos los álbumes del coleccionista.

- [HU01] Al dar click sobre un álbum en la lista completa de álbumes se accede al detalle del álbum.

- [HU01] Al presionar en flecha volver se espera volver al home o a la lista completa de álbumes según desde donde dio click originalmente.

- [HU03] Se espera al ingresar al home tener acceso a la grilla de artistas, al dar click sobre un artista se puede acceder al detalle del artista.

- [HU03] Al presionar en ver todos en la sección de artistas se accederá a la ventana que muestra la lista de todos los artistas del coleccionista.

- [HU03] Al dar click sobre un artista en la lista completa de artistas se accede al detalle del artista.

- [HU03] Al presionar en flecha volver se espera volver al home o a la lista completa de artistas según desde donde dio click originalmente.

- [HU13] Se espera al ingresar al home tener acceso al botón crear premio, al dar click sobre el botón se navega hacia la ventana crear premio.

- [HU13] Al ingresar la información de los campos Organización, Nombre y Descripción se podrá presionar el botón guardar. Luego se guardar se mantiene en la misma ventana.

- [HU13] Al presionar volver en la ventana de crear premio se vuelve al home.
