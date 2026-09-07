## Hans

1. ¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?

La principal ambiguedad fue decicidir lo que no estaba del todo en los requerimientos entregados, ya que al no saber directamente lo que el interesado necesitaba y tener requerimientos mas generales fue dificil bajarlo a requerimientos funcionales y código. Esto se resolvio definiendo las reglas de negocio y supuestos necesarios a lo largo del desarrollo para poder terminar con un proyecto que cumplia con las necesidades.


2. ¿Cuál fue la prueba más útil y qué riesgo permitió reducir?
Encuentro que la prueba mas útil para el desarrollo de la tarea fue el de pedir alguna herramienta con una id inexistente ya que me permitio darme cuenta que faltaba verificación algo que lamentablemente por tiempo y por carga aademica no pude cumplir al 100%, esta prueba está relacionada con el [issue](https://github.com/HanstoC/Entregas-pruebas-software/issues/5) pero que alguien mas pruebe tu codigo te permite darte cuenta que aunque uno crea que se pone en todos los casos posibles no es asi y siempre pueden aparecer problemas a resolver. 


    
3. ¿Qué fallo o comportamiento inesperado detectaron y cómo lo corrigieron? Si no encontraron fallos, justifiquen su confianza en las pruebas.

El principal fallo, fue que no se habia incluido la función para que un mismo usuario solicitante pudiese eliminar una de sus propias reservas (basicamente el solicitante podia reservar pero no podia hacer nada más, hasta que un admin quisiera aprobar o rechazar su solicitud) por lo que gracias a las pruebas pude darme cuenta de este faltante pudiendolo agregar.


    
4. ¿Qué aporte de su compañero o compañera mejoró su trabajo? Incluyan evidencia.

<img width="259" height="151" alt="image" src="https://github.com/user-attachments/assets/d5e48fa4-11fe-4a02-ab15-83663f847849" />
<img width="250" height="153" alt="image" src="https://github.com/user-attachments/assets/124c63b1-1297-4f2f-9f8f-188a27a7a5cd" />

Ya que principalmente me encargue del código los aportes de mi compañero nicolas fueron de buena ayuda para darme cuenta de reglas de negocio que pase por alto o problemas que no vi al momento de programar.


    
5. ¿Qué parte del sistema podría fallar todavía?

Las principales fallas del sistema yo creo que serian de escalabilidad ya que es un sistema simulado, con una base de datos en json lo que podria generar problemas si se utiliza con varios usuarios, ademas de que se tomaron en consideración rut de tipo "maqueta" para la ejecución por lo que el sistema no está preparado para datos de usuarios "reales" pero si se podria modificar en tal caso que se necesitase


6. ¿Qué aprendieron sobre la diferencia entre verificar y validar?

Basicamente aprendimos que verificar comprueba si un programa cumple con sus especificaciones o reglas de diseño, mientras que validar confirma si realmente se satisfacen las necesidades reales del usuario. Además de darnos cuenta de la importancia de estos dos conceptos a la hora de diseñar y tomar decisiones para crear un programa funcional sea cual sea su escala y su fin.


## Nicolás

1. ¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?

Una de las ambigüedades que más influyó en el diseño fue la falta de definición de los límites asociados a los préstamos, especialmente respecto de cuántos equipos podía mantener simultáneamente un solicitante y con cuánta anticipación podía realizar una reserva.    

Estas decisiones se formalizaron mediante las reglas `RN-01` y `RN-02`, y posteriormente se utilizaron para definir criterios de aceptación y casos de prueba, entre ellos `TC-05` y `TC-07`.

2. ¿Cuál fue la prueba más útil y qué riesgo permitió reducir?

Una de las pruebas más útiles fue TC-17: Manejo de entrada inválida, porque permitió detectar que el sistema aceptaba y almacenaba información inconsistente directamente en los archivos JSON. 

Esta prueba permitió reducir el riesgo de corrupción lógica de los datos, ya que información inválida podría afectar posteriormente la disponibilidad de equipos, detección de atrasos, búsquedas, devoluciones y otras funcionalidades que dependen de esos registros.
    
3. ¿Qué fallo o comportamiento inesperado detectaron y cómo lo corrigieron? Si no encontraron fallos, justifiquen su confianza en las pruebas.

Durante las pruebas un comportamiento inesperado es que un solicitante podía generar múltiples solicitudes aun cuando ya poseía un préstamo o solicitud vigente. Según `RN-01`, el usuario debía mantener como máximo un equipo reservado o prestado simultáneamente. Sin embargo, durante la ejecución se observó que el sistema permitía crear nuevas reservas y las almacenaba en `bookings.json`.

Por falta de tiempo no pudo resolverse, el defecto quedo resolverse en la issue #5. 
    
4. ¿Qué aporte de su compañero o compañera mejoró su trabajo? Incluyan evidencia.

Las reglas de negocio y requerimientos definidos por mi compañero Sergio, que se encuentran en la [wiki](https://github.com/HanstoC/Entregas-pruebas-software/wiki/An%C3%A1lisis-de-Requerimiento), para que los casos de prueba que definí se apeguen correctamente a los requerimientos y reglas de negocio, para que pueda validar y verificar el trabajo realizado en el sistema.

<img width="908" height="434" alt="image" src="https://github.com/user-attachments/assets/32a0190f-502d-438c-9bc4-e72bc9cc34de" />

5. ¿Qué parte del sistema podría fallar todavía?

Existe riesgo en:

- manejo de fechas cercanas a los límites definidos
- interacción entre penalizaciones y nuevas solicitudes
- disponibilidad de equipos después de cancelaciones o devoluciones
- persistencia de datos cuando existen registros previamente inconsistentes
- validación de identificadores y tipos almacenados en JSON
- recuperación ante archivos JSON vacíos, incompletos o modificados manualmente

6. ¿Qué aprendieron sobre la diferencia entre verificar y validar?

La **verificación** busca comprobar si el sistema fue construido de acuerdo con las especificaciones definidas, es decir, si nuestros requisitos fueron correctamente implementadas y que satisfaciera los criterios de aceptación.

La **validación** busca comprobar si las reglas y comportamientos definidos realmente representan una solución adecuada para el problema de los usuarios, es decir, si se apegan a las reglas de negocio definidos anteriormente.


## Sergio

1. ¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?
    
La principal ambigüedad estuvo al momento de definir lo que no estaba explicito en el enunciado, ósea, todo lo que faltaba en el requerimiento original, la resolución a esta ambigüedad vino de parte de los supuestos para lograr establecer unos límites claros para el desarrollo de la tarea.

2. ¿Cuál fue la prueba más útil y qué riesgo permitió reducir?

La prueba más útil, bajo mi visión fue la TC-07, que buscaba comprobar si los límites de tiempo en las reservas se respetaban, durante la prueba se encontró una vulnerabilidad, se permitía registrar una reserva después de los 15 días de anticipación máxima.

El riesgo que se permitirá reducir es el acaparamiento a largo plazo, en caso de no detectar este fallo el sistema habría operado sin cumplir las reglas de negocio definidas anteriormente, detectar este fallo permite validar el sistema de manera profunda.
    
3. ¿Qué fallo o comportamiento inesperado detectaron y cómo lo corrigieron? Si no encontraron fallos, justifiquen su confianza en las pruebas.
    
Un fallo que encontramos en el ocaso del proyecto fue que el sistema permitía registrar una solicitud de préstamo cuya fecha se encuentra fuera del límite máximo de anticipación permitido, lastimosamente este fallo no se pudo corregir debido a una falta de tiempo ante la carga académica

4. ¿Qué aporte de su compañero o compañera mejoró su trabajo? Incluyan evidencia.

El aporte que mencionaré fue de parte de mi compañero Hans, que apegándose a los requerimientos que definí, pudo escribir un código que llevara a la vida una propuesta que satisfaga al cliente y su necesidad.
<img width="548" height="129" alt="image" src="https://github.com/user-attachments/assets/4350d327-60d9-492d-89a6-eeb143a0bb31" />
<img width="430" height="131" alt="image" src="https://github.com/user-attachments/assets/ab81d130-4182-4a90-a0b3-cceb54d1ddd1" />
<img width="546" height="307" alt="image" src="https://github.com/user-attachments/assets/dd2211fd-36a5-4b83-93b2-c83f4bb32f86" />

    
5. ¿Qué parte del sistema podría fallar todavía?

Por mi parte considero que el sistema podría considerarse que falló si los requisitos llegan a modificarse, por ejemplo que la cantidad máxima de equipos aumentara a 3, ahí nuestro programa debería validarse de nuevo para que no exista ese fallo.

6. ¿Qué aprendieron sobre la diferencia entre verificar y validar?
    
El valor completo de estos procesos, como no pueden pasarse por alto y deben repetirse de manera constante para poder lograr el mejor producto posible