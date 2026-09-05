# Objetivo

El objetivo de la estrategia de pruebas es que la aplicación desarrollada implemente correctamente los requerimientos `REQ`, reglas de negocio `RN` y criterios de acpetación `CA` definidos para el proyecto.

Las pruebas fueron diseñadas siguiendo un enfoque de caja negra, tomando como referencia los `REQ`, `RN` y `CA` definidos previamente. De esta forma, los resultados esperados de los casos de prueba `TC` fueron establecidos antes de revisar y/o modificar la implementación.

Durante la ejecución y análisis de resultados, se revisó la implementación cuando fue necesario para preparar datos de prueba, reproducir fallos/defectos e identificar sus posibles causas.


# Alcance de las pruebas
  
Las pruebas consideran las siguientes funcionalidades incluidas dentro del [alcance](https://github.com/HanstoC/Entregas-pruebas-software/wiki/An%C3%A1lisis-de-Requerimiento#alcance) del proyecto:

1. Autenticación de usuarios.
1. Control de acceso según rol.
1. Consulta de equipos.
1. Gestión de disponibilidad.
1. Creación de solicitudes de reserva.
1. Aprobación y rechazo de solicitudes.
1. Registro de entregas.
1. Registro de devoluciones.
1. Cancelación de solicitudes.
1. Detección de préstamos atrasados.
1. Manejo de entradas inválidas.
1. Persistencia mediante archivos JSON.
1. Registro de eventos mediante logs.
1. Instalación y ejecución siguiendo el archivo `README.md`.


# Enfoque 

Los casos de prueba fueron diseñados, siguiendo estas categorías:
- **Pruebas funcionales:** verifican el comportamiento esperado de las funcionalidades.
- **Pruebas de borde:** evalúan valores límite, definidos por las reglas de negocio
- **Pruebas negativas:** utilizan operaciones no permitidas o entradas inválidas.
- **Pruebas combinadas:** combinan una o más reglas de negocio para detectar inconsistencias.
- **Prueba de escenario completo:** recorre el ciclo completo de préstamo (solicitud - devolución)

Cada caso de prueba se identifica mediante el formato `TC-XX` y se encuentra relacionado con uno o más requerimientos, reglas de negocio y criterios de aceptación.

# Registro de resultados

Para cada caso de prueba se registra, 

| Campo | Descripción |
|---|---|
| ID | Identificador único del caso, por ejemplo `TC-01`. |
| Requerimiento | Requerimiento relacionado (`REQ-XX`). |
| Regla de negocio | Regla relacionada (`RN-XX`). |
| Criterio de aceptación | Criterio verificado (`CA-XX`). |
| Tipo | Funcional, borde, negativo, combinado o escenario completo. |
| Precondiciones | Estado requerido antes de ejecutar la prueba. |
| Datos de prueba | Usuarios, equipos, fechas u otras entradas utilizadas. |
| Pasos | Secuencia ejecutada por el tester. |
| Resultado esperado | Comportamiento establecido por la especificación. |
| Resultado obtenido | Comportamiento observado durante la ejecución. |
| Estado | `PASS`, `FAIL` o `BLOCKED`. |
| Evidencia | Captura, log, archivo JSON u otra evidencia asociada. |
| Issue | Issue de GitHub relacionado en caso de detectar un defecto. |

---


# Casos de prueba
