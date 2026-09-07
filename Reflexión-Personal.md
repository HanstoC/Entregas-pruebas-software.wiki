## Hans

1. ¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?

La principal ambiguedad fue decicidir lo que no estaba del todo en los requerimientos entregados, ya que al no saber directamente lo que el interesado necesitaba y tener requerimientos mas generales fue dificil bajarlo a requerimientos funcionales y código. Esto se resolvio definiendo las reglas de negocio y supuestos necesarios a lo largo del desarrollo para poder terminar con un proyecto que cumplia con las necesidades.


2. ¿Cuál fue la prueba más útil y qué riesgo permitió reducir?


    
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


## Nicolas

1. ¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?
    


2. ¿Cuál fue la prueba más útil y qué riesgo permitió reducir?

    
3. ¿Qué fallo o comportamiento inesperado detectaron y cómo lo corrigieron? Si no encontraron fallos, justifiquen su confianza en las pruebas.

    
4. ¿Qué aporte de su compañero o compañera mejoró su trabajo? Incluyan evidencia.

    
5. ¿Qué parte del sistema podría fallar todavía?


6. ¿Qué aprendieron sobre la diferencia entre verificar y validar?
    


## Sergio

1. ¿Qué ambigüedad influyó más en el diseño y cómo la resolvieron?
    
La principal ambigüedad estuvo al momento de definir lo que no estaba explicito en el enunciado, ósea, todo lo que faltaba en el requerimiento original, la resolución a esta ambigüedad vino de parte de los supuestos para lograr establecer unos límites claros para el desarrollo de la tarea.

2. ¿Cuál fue la prueba más útil y qué riesgo permitió reducir?
    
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