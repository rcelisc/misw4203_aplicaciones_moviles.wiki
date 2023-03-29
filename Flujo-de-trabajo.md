## Flujo-trabajo

### Repositorios
|Nombre |Ubicación(url/directorio)|Proposito|
|-------|-------------------------|--------|
|Repositorio Proyecto|https://github.com/MISW-4101-Practicas/MISW4101-202214-Grupo032|Proyecto Auto-Perfecto|
||||
||||

### Ramas
|Nombre rama |Repositorio|
|-------|-------------------------|
|main|https://github.com/MISW-4101-Practicas/MISW4101-202214-Grupo032 |
|develop|https://github.com/MISW-4101-Practicas/MISW4101-202214-Grupo032/tree/develop|

### Flujo de integración continua

Para esta semana (Semana 7) se realizará la automatización de flujos de trabajos usando pipeline para lo cual se crearán:

* Un pipeline usando GitHub actions que automatiza la verificación de las pruebas cuando se mezcle la rama de una historia a la rama develop.
* Un pipeline usando GitHub actions que automatice la creación de la rama Release, verifique las pruebas y si son correctas mezclar con la rama main

Para cumplir con esto requerimientos se propone el siguiente flujo:

![Flujo de trabajo para integración contínua](https://user-images.githubusercontent.com/111647103/192115401-54d220f9-f2d7-49ae-98c1-ace76923bddc.gif)


1. Se crea una rama local para desarrollar cada historia de usuario de la semana 7, usando la última versión en el momento del repositorio **develop**.
2. Se envía dicha rama al repositorio remoto.
3. Se desarrolla la funcionalidad de la historia de usuario usando TDD.
4. Se realiza un **push** a la rama remota de la historia de usuario en desarrollo.

A partir de aquí comienza el proceso Automatizado para cumplir con el flujo de integración continua.

5. Se realiza un Pipeline que al momento de enviar un **push** a la rama que implementa la funcionalidad de una historia de usuario, se ejecuten todas las pruebas unitarias desarrolladas hasta el momento, si estas pasan, se proceda a integrar dicha funcionalidad a la rama **develop**
6. Se realiza un merge entre la rama **develop** y la rama **main** en la rama **develop** (para tomar los cambios automáticos realizados por el pipeline en lanzamiento de **release** anteriores), esto se hace en el repo local y luego se hace un **push** de **develop** local a **develop** remote. 
7. Se crea un pipeline que al momento de lanzar un **push** a la rama **develop** con la palabra “**DEPLOY_FIN**”, crear una rama **release** desde la rama **develop**.
8. El segundo trabajo del pipeline anterior consiste en ejecutar pruebas sobre la rama **release** creada y si pasan, proceda a integrar la rama **release** con la rama **main**. 



|Acción |Quién|Cuándo|Dónde|
|-------|-------------------------|--------|----|
|Desarrollar el Pipeline para integrar con la rama **develop**.| @Rodolfo Celis Campos|21/09/2022||
|Desarrollar el Pipeline que crear la rama **release** y ejecuta pruebas, para finalmente integrar a la rama main.| @Rodolfo Celis Campos|21/09/2022|Cita en MS Taams|
|Desarrollar la historia de usuario HU002 Editar información del vehículo, para este caso se usó TDD en Pair Programmig.| @Rodolfo Celis Campos y @Luis Felipe Navarro Julio|22/09/2022|Cita en MS Taams|
|Desarrollar la historia de usuario HU007 (Parte 2) - Sólo la parte de listar mantenimientos, para este caso se usó TDD en Pair Programmig.| @Rodolfo Celis Campos y @Luis Felipe Navarro Julio|22/09/2022|Cita en MS Taams|
|Desarrollar la historia de usuario HU010 - Editar acción de mantenimiento a un automóvil, para este caso se usó TDD.| @Luis Felipe Navarro Julio|24/09/2022||
|Desarrollar la historia de usuario HU003 - Borrar información del vehículo|@Luis Felipe Navarro Julio|17/09/2022|Cita en MS Taams|