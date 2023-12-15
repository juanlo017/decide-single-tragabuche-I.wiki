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
| Cuenca Pérez, Pablo  | 10  |


Enlaces de interés
=====================================

    repositorio: https://github.com/juanlo17/decide-single-tragabuche-I


Indicadores del proyecto
=====================================

Insights del proyecto: https://github.com/juanlo017/decide-single-tragabuche-I/graphs/contributors?from=2023-10-15&to=2023-12-15&type=c

GitHub projects: https://github.com/users/juanlo017/projects/2

| Miembro del equipo | 	Horas | 	Commits | 	LoC | 	Test | 	Issues | 	Incremento | 
| ------------------------------ | -----| ---- | ----- | ----- | ----- | -------------------- |
| Grosso Gómez de Terreros, Javier | HH | 07 | 1828 | 07 | 08 | Implementación de la traducción a diferentes idiomas |
| Sánchez Hossford, Alexander Alicia  |	HH | 09 | 468 | 09 | 08 | Funcionalidad para las votaciones de tipo Sí/No |
| López  Quirós, Juan |	HH | 21 | 306 | 09 | 12 | Funcionalidad de registro e implementación de distintos tipos de postprocesado (borda) |
| Cuenca Pérez, Pablo |	HH | 11 | 413 | 06 | 12 | Funcionalidad de registro e implementación de distintos tipos de postprocesado (parity) |
| Castro Vázquez, Jose  | HH | XX | YY | ZZ | II | Descripción breve |
|TOTAL 	| HH | 48 | 3.015 | 32 | 20 | Se ha implementado en el sistema las traducciones a otros idiomas, las votaciones Si/No, registro de usuarios y se han añadido 2 tipos de postprocesado |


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
6. **Importación de Excel para el censo:**
Esta implementación se llevará a cabo debido a lo tedioso que se puede volver el sistema de censo. Con este incremento se pretende facilitar el trabajo de los administradores permitiéndoles añadir directamente el censo de una votación a través de una importación de un archivo de Excel. En este Excel deberán estar añadidos todos los usuarios que vayan a ser añadidos a la votación así como la propia votación en la que van a estar censados. Con este sistema todos los usuarios serán añadidos sin dificultades mas allá de la de realizar el Excel.


En cada uno de estos incrementos están asumidos los añadidos de tests. Además de los tests informales que deberán ser realizados por varios o todos los miembros deben contar con una batería de formales. Estos tests no deben ser de algún tipo en concreto, principalmente se realizarán tests unitarios por la simplicidad de los mismos pero los miembros del equipo son libres de realizar tests pair-wise, n-wise, regresión, CRUD...etc. Por supuesto, los incrementos deben poder superar estos tests o de lo contrarios no serán añadidos como completos.




Descripción del sistema (1.500 palabras aproximadamente)
=====================================

Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
=====================================


Para desarrollar el proyecto, a nivel interno del subequipo de decide-single-tragabuche-I, elegimos algunas de las tareas sugeridas en la wiki y las asignamos a cada miembro del equipo en el tablero de GitHub Projects.

Para trabajar de manera conjunta, hemos usado las siguientes herramientas:

- WhatsApp: Mediante un grupo formado por todos los integrantes del equipo, se he llevado a cabo el seguimiento y control del proyecto.
- Discord: A través de un servidor de esta herramienta, hemos realizado una serie de llamadas para solucionar las incidencias que nos han surgido durante el desarrollo del proyecto, consultar dudas al resto del equipo o intercambiar cualquier información relacionada con el proyecto.
- Issues: Una vez definida la gestión de incidencias, se empezó a usar las propias herramientas que proporciona Github.
- GitHub Projects: Además de las issues, se empezó a usar el tablero kanban de GitHub Projects para ayudar a la gestión de las issues.

Además de emplear las herramientas hasta ahora nombradas, también hemos trabajado con:

- GitHub Actions: Para la integración continua.
- Codacy: Para la gestión de la calidad.
- Docker: Para el despliegue de contenedores.

Proceso:
   
- Análisis y elección de posibles cambios: Primero se analizan los posibles cambios que hacer en el proyecto de decide, mirando las propuestas de cambio de la wiki de la asignatura y eligiendo aquella que sea oportuna implementar.
- Crear issue: Utilizando la plantilla descrita en el documento de gestión de issues del grupo de trabajo creamos la issue correspondiente a la funcionalidad. Esta debe incluir una descripción, persona responsable del cambio y responsable de revisión del cambio, fecha de reporte y fecha estimada finalización. Hay que incluir también las tags correspondientes de prioridad y la tag de feature de la issue.
- Crear la rama correspondiente a la funcionalidad: Se creará la rama para dicha funcionalidad, siguiendo la gestión de ramas descrita en la metodología de ramas gitflow. Esto se puede hacer desde el propio github o de manera local con los comandos: `git branch <nombre>` (crea la rama), y posteriormente ejecutar el comando: `git push -u origin <nombre-rama>` (añade la rama al repositorio remoto).
- Hacer los cambios correspondientes para la funcionalidad.
- Hacer testing de la funcionalidad.
- Probar que los tests corren tras efectuar los cambios con el comando: `./manage.py test`
- Committear cambios: Se efectuan los commits (idealmente deben ser commits atómicos), comando: `git commit -a` o `git add <archivos a añadir>` seguido de `git commit`.  A continuación se abrirá en la consola un fichero para el mensaje de commit que se deberá hacer comforme a lo descrito respecto a mensajes de commit en el documentos de constitución del proyecto.
- Pushear cambios a la rama remota con el comando: `git push`
- Cuando estén los cambios en la rama, se debe crear una pull request hacia develop donde se ejecutará el workflow 'django.yml' para comprobar que el build de la aplicación funciona.
- A continuación, el revisor asignado a la issue debe revisar que está bien implementado y debe aprobar la pull request para poder hacer merge de los cambios, si no está bien la funcionalidad o falta algo se rechazará la pull request.
- Cuando estos 2 checks se han superado, se podrá hacer el merge de las funcionalidades a develop y posteriormente a master.
- Se cierra la issue.
- Si procede se creará y pusheará una tag al repo y el workflow de releases se encargará a hacer la release de la tag asociada.


Entorno de desarrollo (800 palabras aproximadamente)
=====================================

Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

Ejercicio de propuesta de cambio 
=====================================
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.


Conclusiones y trabajo futuro
=====================================
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega