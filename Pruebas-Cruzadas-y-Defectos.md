# Objetivo

El objetivo de las pruebas cruzadas es reducir el sesgo asociado a que una misma persona diseñe, implemente y pruebe una funcionalidad, permitiendo que otro integrante del equipo evalúe el comportamiento del sistema utilizando como referencia los [requerimientos, reglas de negocio y criterios de aceptación](https://github.com/HanstoC/Entregas-pruebas-software/wiki/An%C3%A1lisis-de-Requerimiento) definidos previamente. 

En este proyecto, la implementación inicial de la aplicación estuvo concentrada principalmente en uno de los integrantes. Debido a esta distribución, la estrategia de pruebas cruzadas se organizó en dos etapas:

- **Primera ejecución cruzada:** el integrante que tuvo menor participación en el desarrollo inicial diseña, revisa y ejecuta casos de prueba sobre funcionalidades implementadas principalmente por su compañero.
- **Reejecución cruzada posterior a correcciones:** los defectos detectados se distribuyen entre ambos integrantes para su corrección. Una vez aplicada una corrección, el integrante que no realizó dicha modificación vuelve a ejecutar o revisar el caso de prueba relacionado.

# Organización de las pruebas cruzadas

La siguiente tabla resume la distribución efectiva de las pruebas cruzadas realizadas:

PLACEHOLDER
| Caso de Prueba | Funcionalidad | Diseñado por | Implementado / corregido por | Ejecutado por | Resultado |
|---|---|---|---|---|---|
| TC-XX | [Funcionalidad] | Integrante A | Integrante B | Integrante A | PASS / FAIL |
| TC-XX | [Funcionalidad] | Integrante B | Integrante A | Integrante B | PASS / FAIL |
| TC-XX - Reejecución | [Funcionalidad corregida] | Integrante B | Integrante B | Integrante A | PASS / FAIL |

# Flujo gestión de los defectos

1. Ejecutar el caso de prueba sobre la versión actual de la aplicación.
1. Registrar el resultado obtenido y la evidencia correspondiente.
1. Determinar si la diferencia corresponde a un defecto de implementación.
1. Registrar el defecto mediante un Issue en GitHub.
1. Asignar la corrección a uno de los integrantes.
1. Implementar la corrección y asociarla al Issue correspondiente.
1. Solicitar al integrante que no realizó la corrección que reejecute el caso de prueba original.
1. Registrar el resultado de la reejecución.
1. Cerrar el Issue únicamente si la reejecución produce el resultado esperado.

# Resumen de los defectos encontrados
 PLACHEHOLDER
ID Defecto | Caso de Prueba | Descripción | Severidad | Issue | Corregido por | Reejecutado por | Resultado final
-- | -- | -- | -- | -- | -- | -- | --
DEF-01 | TC-XX | [Descripción] | Alta / Media / Baja | #XX | Integrante A | Integrante B | PASS / FAIL
DEF-02 | TC-XX | [Descripción] | Alta / Media / Baja | #XX | Integrante B | Integrante A | PASS / FAIL


# Detalle de los defectos

