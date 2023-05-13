# Diseño Arquitectónico

## Arquitectura de paquetes
En el siguiente diagrama se puede apreciar la implementación del patrón de arquitectura MVVM, presentado en la sesión "Diagrama de arquitectura". Dentro de la aplicación (app) tenemos tres componentes principales:
* La capa de presentation, que contiene los componentes de views junto con sus correspondientes viewmodels.
* La capa de data, que contiene todos los componentes de la lógica de negocio. Comenzando con el nivel inferior, donde tenemos el model, el datasource (donde tenemos remoteDataSource y localDataSource de cache, donde el paquete network y cache sirven como utilidad), y finalmente el repositorio para entregar al viewmodel de presentation.
* El componente DI es el inyector de dependencias y contiene todos los inyectores necesarios para que la aplicación tenga alta coherencia y bajo acoplamiento.  

Importante resaltar que el diseño arquitectónico refleja la implementación de las historias de usuario seleccionadas (HU001, HU002, HU003, HU004, HU005 y HU006).  
![image](https://github.com/rcelisc/misw4203_aplicaciones_moviles/assets/31069035/376d6a5f-b7a8-4cc6-8f40-d74c9b1dcee5)

Adicional a la arquitectura MVVM, se hizo uso del patrón de Repository Pattern y Service Adapter Pattern estando estos en los siguientes paquetes:  
![image](https://user-images.githubusercontent.com/31069035/235329971-e2e5fefd-8db9-40ab-8d78-03c39e81a160.png)
![image](https://user-images.githubusercontent.com/31069035/235329977-f268784d-22fe-4737-9e04-d738500c12a1.png)
![image](https://github.com/rcelisc/misw4203_aplicaciones_moviles/assets/31069035/f779a1f2-7576-4fe4-98c4-fc00c3cf1d21)

## Diagrama de arquitectura
Patrón de arquitectura MVVM.
![image](https://github.com/rcelisc/misw4203_aplicaciones_moviles/assets/31069035/fec03895-fde0-4259-aa44-0505eb46d202)

## Diagrama de contexto
Según el contexto del problema, tenemos "Se espera que por medio de este sistema los usuarios visitantes y los coleccionistas puedan conocer los vinilos disponibles..."
![image](https://user-images.githubusercontent.com/31069035/235329056-1b4f2453-9b92-42d2-ac80-75b72305d1a6.png)

## Diagrama de clases

![image](https://user-images.githubusercontent.com/31069035/235329139-2ddf28b1-20d6-4bba-9228-ecc30a347ff3.png)

## Diseño GUI

![image](https://user-images.githubusercontent.com/31069035/235329213-58ca6f44-b791-41a4-a928-42f26cda5cd9.png)
![image](https://user-images.githubusercontent.com/31069035/235329176-03503399-4908-4235-8dee-e348f733b856.png)
