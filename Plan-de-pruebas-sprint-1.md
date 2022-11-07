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

# Plan de Pruebas Sprint 1

- [HU01] Desde el `home` dar clic al botón `álbumes`. **Resultado Esperado**: Acceder a la página Lista de álbumes y visualizar el listado de álbumes disponibles desde el backend.

- [HU01] Al presionar en `flecha volver` desde la lista de álbumes. **Resultado Esperado**: Volver al Home.

- [HU03] Desde el `home` dar clic al botón `músicos`. **Resultado Esperado**: Acceder a la página Lista de músicos y visualizar el listado de músicos disponibles desde el backend.

- [HU03] Desde el `home` dar clic al botón `bandas`. **Resultado Esperado**: Acceder a la página Lista de bandas y visualizar el listado de músicos disponibles desde el backend.

- [HU03] Al presionar en `flecha volver` desde la lista de músicos. **Resultado Esperado**: Volver al Home.

- [HU13] Se espera al ingresar al home tener acceso al botón `crear premio`, al dar click sobre el botón se navega hacia la ventana crear premio. **Resultado Esperado**: Acceder al listado de premios.

- [HU13] Al ingresar la información de los campos Organización, Nombre y Descripción se podrá presionar el botón guardar. Luego se guardar se mantiene en la misma ventana. **Resultado Esperado**: Se guarda correctamente le nuevo registros.

- [HU13] Al presionar volver en la ventana de crear premio se vuelve al home. **Resultado Esperado**: Volver al Home.

# Resultados Test con Espresso y JUnit4

Se ejecutaron con éxito las pruebas E2E del plan de pruebas propuesto

<img width="572" alt="Captura de pantalla 2022-11-06 a la(s) 23 03 51" src="https://user-images.githubusercontent.com/78032463/200211958-68840871-06c4-423d-96c5-a9ef78c2e6db.png">


