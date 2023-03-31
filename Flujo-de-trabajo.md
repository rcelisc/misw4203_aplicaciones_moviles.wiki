## Flujo-trabajo - Gitflow
A continuación se propone un flujo de trabajo base para el desarrollo del proyecto del curso.

### Repositorios
|Nombre |Ubicación(url/directorio)|Proposito|
|-------|-------------------------|--------|
|Repositorio Proyecto|https://github.com/rcelisc/misw4203_aplicaciones_moviles| Vinilo App|


### Ramas
|Nombre rama   | Propósito |
|---|---|
| Master/Main | Esta rama contiene el paquete de funcionalidades entregadas al cliente. |
| Hotfix | Esta rama es extendida para realizar parches prioritarios y urgentes a Master/Main y posteriormente a Desarrollo. |
| Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquÃ­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código. |
| Desarrollo  | En esta rama se integran los cambios desarrollados en cada feature. |
| Features | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

## Flujo
![image](https://user-images.githubusercontent.com/31069035/217922597-604930b5-8f91-44cf-a241-e1af61b28036.png)
  
## Acuerdos  
| Acción   | Quién   | Cuándo   | Descripción/Dónde   |
|---|---|---|---|
| Realizar cambios a develop o master/main | Desarrolladores | Al realizar cambios a develop o master/main  | Esta prohibido realizar cambios directos a develop y/o master/main, para ello de debe respectar el flujo realizando pull request |
| Crear pull request | Desarrolladores | Al crear pull request  | El pull request debe contener una descripción, el link del ticket en Jira y una evidencia de lo realizado |
| Crear commit | Desarrolladores | Al crear commit  | El commit debe cumplir el siguiente formato: tipo(entidad):(descripción). Ejemplo: "feat(Cliente): registrar cliente" |
| Crear rama feature | Desarrolladores | Al crear rama feature  | La rama feature debe extenderse de la rama develop y cumplir el siguiente formato: feat/(hu)/(usuario)/(descripción). Ejemplo: "feat/HU001/jorcasca/ver_listado_entrenadores" |
| Pull request de rama feature | Desarrolladores | Al crear pull request de rama feature  | El pull request de la rama feature debe hacerce hacia develop  |
| Integrar pull request de rama feature | Desarrolladores | Al integrar pull request de rama feature  | El pull request de la rama feature solo debe ser integrado a la rama develop despues de una aprobación del lider de la semana, no debe tener conflictos y debe haber pasado los tests |
| Crear rama release | Desarrolladores | Al crear rama release| La rama release debe extenderse de la rama develop y cumplir el siguiente formato: release/(version). Ejemplo: "release/v1.0.0" |
| Pull request de rama release | Desarrolladores | Al crear pull request de rama release | El pull request de la rama release debe hacerce hacia una rama master/main |
| Integrar pull request de rama release | Desarrolladores | Al integrar pull request de rama release| El pull request de la rama release solo debe ser integrado a la rama master/main despues de una aprobación del lider de la semana, no debe tener conflictos y debe haber pasado los tests |
| Crear rama hothix | Desarrolladores | Al crear rama hotfix | La rama hotfix debe extenderse de la rama master/main y cumplir el siguiente formato: hotfix/(descripción). Ejemplo: "hotfix/actualizar_url" |
| Pull request de rama hothix | Desarrolladores | Al crear pull request de rama hothix | El pull request de la rama hothix debe hacerce hacia una rama master/main |
| Integrar pull request de rama hothix | Desarrolladores | Al integrar pull request de rama hothix | El pull request de la rama hothix solo debe ser integrado a la rama master/main y develop despues de una aprobación del lider de la semana, no debe tener conflictos y debe haber pasado los tests |




