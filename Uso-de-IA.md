## Código
Para la lógica del código y la ejecución de este no se utilizó directamente inteligencia artificial. Pero si se utilizó para resolver dudas sobre las librerias utilizadas y sugerencias para utilizar de mejor manera los logs.
 # Herramientas utilizadas:
- Gemini

# Ejemplos de prompts utilizados:
 - "Esta es mi funcion registrar usuarios: "Se pega la función pertinente" actualmente estoy realizando un sistema de reservas de usuario en python con una base de datos simulada en json, cual seria una buena forma limpia y util de utilizar los logs para poder darle seguimiento a mi código y a los posibles errores que se presenten mas adelante"
- " Cuales son los parametros de sentry a cambiar para utilizar la libreria looging de python"

Gracias a que los prompts utilizados y el código ya estaba avanzado las respuestas entregadas por gemini fueron de utilidad, en el primer caso recomendando secciones clásicas donde utilizar logs (ya sea cuando falla el inicio de sesión, cuando no encuentra el archivo a leer o se ingresa un dato inesperado) lo que se comprobo revisando la documentación de [logging](https://docs.python.org/es/3/howto/logging.html) y páginos de internet que cuentan con ejemplos del uso d ela libreria.
Para el segundo caso, que fue más particular se comparo además con las liberrias de sentry, pero fue mas que nada por que en un principio se estaba utilizando un ejemplo erroneo para comenzar a utilizarlo (la ia ayudo a darnos cuenta de como inicializarlo ien en el codigo para utilizar los logs de logging)

La decicisión de diseño general y funcionamiento del código no se delego a la IA, en primera instancia se realizo la lógica y al momento de tener ya los dos perfiles realizados y funcionando se comenzo con los logs, lo que queda además expuesto en los commits del repositorio.

Debido a que en este momento no se uso la IA de manera excesiva no hubieron recomendaciones dudosas, a lo más formas de simplificar algunos ciclos pero se descartaron ya que se siguio la implementación seleccionada por nosotros para que sea mas legible para cualquier persona.

## WIKI

El principal uso de la inteligencia artificial en la sección de wiki fue para mantener una redacción formal en todo momento además de delegar tareas laboriosas (como la creación de las tablas en md)