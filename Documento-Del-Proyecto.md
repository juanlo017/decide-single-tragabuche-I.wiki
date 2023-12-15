Decide-Single-Tragabuche-1
=====================================


    grupo 3
    Curso escolar: 2023/2024
    Asignatura: Evolución y gestión de la configuración

Miembros del equipo 
=====================================

| Miembro | Implicacion |
| ---------------------------------| ------------- |
| Grosso Gómez de Terreros, Javier  | 10  |
| Castro Vázquez, Jose  | 10  |
| Sánchez Hossford, Alexander Alicia  | 10  |
| López  Quiros, Juan | 10  |
| Albalat Ortiz, Samuel  | 10  |
| Cuenca Pérez, Pablo  | 10  |


Enlaces de interés
=====================================

    repositorio: https://github.com/juanlo17/decide-single-tragabuche-I


Indicadores del proyecto
=====================================

(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | 	Horas | 	Commits | 	LoC | 	Test | 	Issues | 	Incremento | 
| ------------------------------ | -----| ---- | ----- | ----- | ----- | -------------------- |
| Grosso Gómez de Terreros, Javier |	HH 	| XX | YY | ZZ | II | Descripción breve |
| Castro Vázquez, Jose  |	HH 	| XX | YY | ZZ | II | Descripción breve |
| Sánchez Hossford, Alexander Alicia  |	HH 	| XX | YY | ZZ | II | Descripción breve |
| López  Quiros, Juan |	HH 	| XX | YY | ZZ | II | Descripción breve |
| Albalat Ortiz, Samuel |	HH 	| XX | YY | ZZ | II | Descripción breve |
| Cuenca Pérez, Pablo |	HH 	| XX | YY | ZZ | II | Descripción breve |
|TOTAL 	| HH | tXX | tYY | ZZ | II | Descripción breve |

Siendo cada atributo de la tabla respecto a cada miembro del proyecto y el total de la siguiente forma:

    Horas: número de horas empleadas en el proyecto
    Commits: commits realizados
    LoC: lineas de codigo generadas
    Test: tests realizados
    Issues: issues del proyecto generadas por el equipo
    Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto


Integración con otros equipos
=====================================

Ninguna, es un proyecto Single


Resumen ejecutivo (800 palabras aproximadamente)
=====================================
La decisión de tareas a realizar se abordó con mucha libertad, se decidió que, ya que pertenecíamos a un equipo de categoría "single", podíamos tomar las tareas que nos pareciesen mas interesantes de manera individual.
Esta aplicación se encuentra desarrollada en un entorno de trabajo diferente a cualquiera que hayan utilizado los miembros del equipo. Ya que disponíamos de seis miembros en el equipo de desarrollo del proyecto, decidimos que la mejor idea era dividirnos por parejas para poder hacer uso de la estrategia de "peer programming". Esta estrategia consiste en que un miembro de la pareja comparte su pantalla y realiza sus tareas mientras que otro miembro se encuentra a su lado, no revisando sus tareas, sino su trabajo. De esta manera podíamos encontrar una manera de hacer frente a los retos que nos propone la aplicación decide y Django. 
A continuación, se enumerarán las tareas que se han realizado junto a una breve descripción de cada método:
1. **Traducciones:**
Para la implementación de traducciones se han realizado cambios tanto al backend como al frontend para añadir a la pantalla la posibilidad de que se puedan realizar cambios de idioma. Se han implementado una gran cantidad de los mismos, entre ellos encontramos algunos mas interesantes como el esperanto o el turco.
2. **Votación Si/No:**
La votación si/no resulta bastante auto descriptiva en el título. Para la implementación de este tipo de votación se decidió añadir una posibilidad nueva en la lista de votaciones y la votación cuenta con la peculiaridad de que los campos de respuestas no pueden ser rellenados. Las posibilidades de respuesta se añaden automáticamente al seleccionar el tipo de pregunta que se esta realizando. 
Contar con este tipo de votación resulta de gran ayuda para ciertas preguntas y ahorra tiempo en la realización de las mismas.
3. **PostProcesado de paridad:**
El PostProcesado de paridad se realizó en la parte de backend de la aplicación. Este sistema de PostProcesado busca igualar los votos tras los resultados de la votación. Este procesa busca reajustar los resultados de la votación con algún propósito. En algunas ocasiones puede ser con la intención de buscar algún tipo de cuota pero principalmente se usa con la idea de igualar un resultado cuando la votación inicia de manera dispar. Es decir, cuando una votación ya cuenta con un número de votos antes de iniciarse.
4. **Registro de nuevos usuarios:**
El registro de nuevo usuarios se realizó con la intención de permitir a nuevos usuarios darse de alta en el sistema decide. Estos nuevos usuarios rellenarían un formulario con distintos campos para poder ser añadidos a la base de datos general. Donde un administrador los añadiría al censo de una votación para permitirles acceder a la misma.
Un sistema para realizar login no requiere ser implementado ya que la pantalla en la que se realizan las votaciones dispone de un sistema de login.
5. **PostProcesado de Borda:**
El PostProcesado de borda es notablemente mas complejo que el de paridad. No es comúnmente utilizado como PostProcesado ya que es un sistema de votación en si mismo. El sistema de Borda inicia asignando una serie de puntos a cada opción y ordena las distintas opciones según esta serie de puntos que se les han asignado. Los puntos de cada opción se acumulan a lo largo de todas las votaciones realizadas y la opción ganadora resultará ser la que ha obtenido una mayor puntuación a lo largo del proceso.

En cada uno de estos incrementos están asumidos los añadidos de tests. Además de los tests informales que deberán ser realizados por varios o todos los miembros deben contar con una batería de formales. Estos tests no deben ser de algún tipo en concreto, principalmente se realizarán tests unitarios por la simplicidad de los mismos pero los miembros del equipo son libres de realizar tests pair-wise, n-wise, regresión, CRUD...etc. Por supuesto, los incrementos deben poder superar estos tests o de lo contrarios no serán añadidos como completos.




Descripción del sistema (1.500 palabras aproximadamente)
=====================================

Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
=====================================

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente.

Entorno de desarrollo (800 palabras aproximadamente)
=====================================

Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

Ejercicio de propuesta de cambio 
=====================================
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

- Análisis de posibles cambios.
- Elección de la funcionalidad.
- Crear issue con la plantilla correspondiente, eligiendo responsables, fecha de reporte, fecha estimada finalización, descripción de la    funcionalidad.
- Crear la rama correspondiente a la funcionalidad.
- Hacer los cambios correspondientes para la funcionalidad.
- Hacer testing de las ramas.
- Committear cambios, pushear cambios a la rama.
- Cuando estén los cambios en la rama crear una pull request a develop donde se runeará el workflow para cmprobar que los testing funcionan.
- El revisor de la issue debe revisar que está bien implementado y debe aprobar la pull request para poder hacer merge de los cambios, si no está bien la funcionalidad o falta algo se rechazará la pull request.
- Se cierra la issue.
- Si procede se creará y pusheará una tag al repo y el workflow de releases se encargará a hacer la release de la tag asociada.

Conclusiones y trabajo futuro
=====================================
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega