# Objetivo

El objetivo de las pruebas cruzadas es reducir el sesgo asociado a que una misma persona diseñe, implemente y pruebe una funcionalidad, permitiendo que otro integrante del equipo evalúe el comportamiento del sistema utilizando como referencia los [requerimientos, reglas de negocio y criterios de aceptación](https://github.com/HanstoC/Entregas-pruebas-software/wiki/An%C3%A1lisis-de-Requerimiento) definidos previamente. 

En este proyecto, la implementación inicial de la aplicación estuvo concentrada principalmente en uno de los integrantes. Debido a esta distribución, la estrategia de pruebas cruzadas se organizó en el integrante que tuvo menor participación en el desarrollo inicial diseña, revisa y ejecuta casos de prueba sobre funcionalidades implementadas principalmente por su compañero.

# Flujo gestión de los defectos

1. Ejecutar el caso de prueba sobre la versión actual de la aplicación.
1. Registrar el resultado obtenido y la evidencia correspondiente.
1. Determinar si la diferencia corresponde a un defecto de implementación.
1. Registrar el defecto mediante un Issue en GitHub.
1. Asignar la corrección a uno de los integrantes.
1. Implementar la corrección y asociarla al Issue correspondiente.


# Resumen de los defectos encontrados
| ID Defecto | Caso de Prueba | Descripción | Severidad | Issue |
|---|---|---|---|---|
| DEF-01 | TC-16 | El `README.md` no permite instalar y ejecutar correctamente la aplicación debido a que no especifica la dependencia `sentry-sdk`. | Media | #1 |
| DEF-02 | TC-19 | El usuario Solicitante no dispone de una opción para eliminar o cancelar su propio préstamo cuando se encuentra en estado `Solicitud Realizada`. | Media | #2 |
| DEF-03 | TC-05 | El sistema permite que un mismo Solicitante mantenga múltiples solicitudes o préstamos simultáneamente, incumpliendo el límite definido. | Alta | #3 |
| DEF-04 | TC-07 | El sistema permite registrar reservas que superan el límite máximo de 14 días establecido por la regla de negocio. | Media | #4 |
| DEF-05 | TC-17 | El sistema acepta y almacena entradas inválidas, incluyendo fechas imposibles e identificadores de herramientas inexistentes. | Alta | #5 |
| DEF-06 | TC-14 | El sistema no aplica el veto de 7 días después de que un usuario realiza una devolución atrasada y permite generar nuevas solicitudes. | Alta | #6 |




