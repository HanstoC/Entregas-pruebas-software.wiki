# Objetivo

El objetivo de las pruebas cruzadas es reducir el sesgo asociado a que una misma persona diseñe, implemente y pruebe una funcionalidad, permitiendo que otro integrante del equipo evalúe el comportamiento del sistema utilizando como referencia los [requerimientos, reglas de negocio y criterios de aceptación](https://github.com/HanstoC/Entregas-pruebas-software/wiki/An%C3%A1lisis-de-Requerimiento) definidos previamente. 

En este proyecto, la implementación inicial de la aplicación estuvo concentrada principalmente en uno de los integrantes. Debido a esta distribución, la estrategia de pruebas cruzadas se organizó en dos etapas:

- **Primera ejecución cruzada:** el integrante que tuvo menor participación en el desarrollo inicial diseña, revisa y ejecuta casos de prueba sobre funcionalidades implementadas principalmente por su compañero.
- **Reejecución cruzada posterior a correcciones:** los defectos detectados se distribuyen entre ambos integrantes para su corrección. Una vez aplicada una corrección, el integrante que no realizó dicha modificación vuelve a ejecutar o revisar el caso de prueba relacionado.

# Organización de las pruebas cruzadas

La organización se registrará mediante la siguiente tabla:

| Caso de Prueba | Funcionalidad | Diseñado por | Implementado / corregido por | Ejecutado por | Resultado |
|---|---|---|---|---|---|
| TC-XX | [Funcionalidad] | Integrante A | Integrante B | Integrante A | PASS / FAIL |
| TC-XX | [Funcionalidad] | Integrante B | Integrante A | Integrante B | PASS / FAIL |
| TC-XX - Reejecución | [Funcionalidad corregida] | Integrante B | Integrante B | Integrante A | PASS / FAIL |

# Detalle de los defectos

