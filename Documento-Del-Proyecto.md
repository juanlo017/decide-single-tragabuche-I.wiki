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
| Sánchez Hossford, Alexander Alicia  | 10  |
| López  Quiros, Juan | 10  |
| Cuenca Pérez, Pablo  | 10  |
| Castro Vázquez, Jose  | -  |
| Albalat Ortiz, Samuel  | -  |


Enlaces de interés
=====================================

    repositorio: https://github.com/juanlo17/decide-single-tragabuche-I


Indicadores del proyecto
=====================================

Insights del proyecto: https://github.com/juanlo017/decide-single-tragabuche-I/graphs/contributors?from=2023-10-15&to=2023-12-15&type=c

GitHub projects: https://github.com/users/juanlo017/projects/2

| Miembro del equipo | 	Horas | 	Commits | 	LoC | 	Test | 	Issues | 	Incremento | 
| ------------------------------ | -----| ---- | ----- | ----- | ----- | -------------------- |
| Grosso Gómez de Terreros, Javier | 55 | 14 | 3057 | 20 | 11 | Implementación de la traducción a diferentes idiomas |
| Sánchez Hossford, Alexander Alicia  |	50 | 12 | 553 | 14 | 14 | Funcionalidad para las votaciones de tipo Sí/No, configuracion docker |
| López  Quirós, Juan |	51 | 23 | 314 | 09 | 12 | Funcionalidad de registro e implementación de distintos tipos de postprocesado (borda), workflow releases y build, configuracion docker |
| Cuenca Pérez, Pablo |	50,5 | 14 | 455 | 09 | 12 | Funcionalidad de registro e implementación de distintos tipos de postprocesado (parity),  workflow releases y build, configuracion docker |
| Castro Vázquez, Jose  | HH | XX | YY | ZZ | II | Abandona equipo |
| Albalat Ortiz, Samuel  | HH | XX | YY | ZZ | II | Abandona equipo |
|TOTAL 	| 206,5  | 63 | 4.379 | 52 | 24 | Se ha implementado en el sistema las traducciones a otros idiomas, las votaciones Si/No, registro de usuarios y se han añadido 2 tipos de postprocesado |


Integración con otros equipos
=====================================

Ninguna, es un proyecto Single


Resumen ejecutivo (800 palabras aproximadamente)
=====================================
En este documento recogeremos los puntos mas importantes que se han tenido en cuenta y mantenido a la hora de realizar el proyecto “decide-single-tragabuche-1”.
En primer lugar, comenzaremos hablando de la **Descripción del sistema**:
Esta aplicación se encuentra desarrollada en un entorno de trabajo diferente a cualquiera que hayan utilizado los miembros del equipo. Ya que disponíamos de seis miembros en el equipo de desarrollo del proyecto, decidimos que la mejor idea era dividirnos por parejas para poder hacer uso de la estrategia de "peer programming". Esta estrategia consiste en que un miembro de la pareja comparte su pantalla y realiza sus tareas mientras que otro miembro se encuentra a su lado, no revisando sus tareas, sino su trabajo. De esta manera podíamos encontrar una manera de hacer frente a los retos que nos propone la aplicación decide y Django. 
A continuación, se enumerarán las tareas que se han realizado junto a una breve descripción de cada método:
1. **Traducciones:**
Se han añadido traducciones a mas de 5 idiomas diferentes para que usuarios de múltiples países puedan usar la aplicación
2. **Votación Si/No:**
Se ha añadido este tipo de votación para simplificar la creación de las mismas
3. **PostProcesado de paridad:**
Se añadió este PostProcesado con el interés de poder aplicar la paridad a votaciones dispares de inicio.
4. **Registro de nuevos usuarios:**
Con este incremento ahora los usuarios podrán darse de alta de manera independiente a los administradores facilitando la tarea de los mismos.
5. **PostProcesado de Borda:**
Este PostProcesado se añadió para aumentar la variedad de posibles PostProcesado.
6. **Importación de Excel para el censo:**
Esta implementación se realiza para añadir calidad de uso para los administradores a la hora de añadir censos.
En cada uno de estos incrementos están asumidos los añadidos de tests. Además de los tests informales que deberán ser realizados por varios o todos los miembros deben contar con una batería de formales. Estos tests no deben ser de algún tipo en concreto, principalmente se realizarán tests unitarios por la simplicidad de los mismos pero los miembros del equipo son libres de realizar tests pair-wise, n-wise, regresión, CRUD...etc. Por supuesto, los incrementos deben poder superar estos tests o de lo contrarios no serán añadidos como completos.

Para continuar, hablaremos acerca del **Proceso de desarrollo**:

Para trabajar entre todos los miembros utilizamos como medios de comunicación tanto informales como WhatsApp o discord, donde se crearon grupos con todos los miembros para que pudiésemos comunicarnos, como círculos de comunicación mas formales como las issues de github o el tablero “projects” del repositorio.
Para poder mantener un ciclo de integración continúa se hizo uso de herramientas como Github Actions y Codacy. De esta manera se agilizaba enormemente la integración de los distintos incrementos pues podían probarse antes de tratar de unirlos al resto del proyecto.

El proceso de realización del **Desarrollo de un incremento** sería el siguiente:

En primer lugar, se haría un análisis y una elección del incremento a realizar. 
A continuación, se crearía una issue en github y una rama correspondiente a dicha issue. 
Más tarde se realiza la redacción del código, su pack de testeos, comprobando que todo funciona correctamente por supuesto. 
Finalmente se realiza un commit, un push a la rama y, tras comprobar que no hay conflictos, que pasa el workflow y ha sido revisado y aprobado con un “check” en el “pull request” por parte de otro compañero, esa funcionalidad será añadida la rama principal y se lanzará una nueva release incrementando la versión en la que nos encontramos según corresponda con el apartado de gestión del versionado del proyecto.

Continuaremos con el **Entorno de desarrollo**:

El entorno de desarrollo que se ha utilizado en la aplicación decide es Django. Casi todos los miembros, cinco para ser exactos, han utilizado máquina virtual haciendo uso de la aplicación VirtualBox con la imagen de Ubuntu proporcionada por decide. Estas imágenes contenían la versión 22.04.3 de Ubuntu. 
Para la realización del código se ha utilizado Visual Studio.

Entre las aplicaciones necesarias incluidas en el requirements.txt destacaremos:
Django y todas sus variantes, Coverage, Selenium y Pynose. Estos últimos los utilizaremos para poder realizar tareas de testing, así como análisis del código.

Finalmente enumeraremos las herramientas que han sido necesarias para llevar a cabo este proyecto:
Git y Github para la gestión del código, Ubuntu como sistema operativo, Pip para gestión de paquetes y finalmente Postgres para gestionar las bases de datos.




Descripción del sistema (1.500 palabras aproximadamente)
=====================================

Decide es un sistema de voto electrónico educativo seguro, que da una solución al proceso de votación. Es sencillo y garantiza seguridad al estar encriptado de punto a punto. Tambien da anonimato gracias al uso de votación secreta.
Este sistema software es libre y público, con el codigo en GitHub (https://github.com/juanlo017/decide-single-tragabuche-I). Se destaca por su arquitectura modular o subsistemas independientes conectados mediante API y tiene capacidad para abordar el problema de la votación de manera efectiva, aunque no necesariamente para su implementación en entornos de uso real.

Cada modulo se encarga de una tarea especifica en la aplicación, coordinándose entre dos o mas subsistemas cuando es necesario. Estos Módulos son:
 
- **Base**: tiene un funcionamiento similar a las librerías. Se encarga de las funcionalidades comunes del sistema. 
- Autenticación: se encarga de la autenticación de los votantes al acceder a la pagina de votación, sirviendo posteriormente para comprobar si puedes votar en la votación al a que se ha accedido. Ahora funciona accediendo con un usuario y contraseña. 
- **Censo**:  esta fuertemente relacionado con el módulo de autenticación explicado anteriormente. Se encarga de controlar y autorizar quien puede votar en que votación. Funciona asociando un usuario a la votación, y quien no tenga esa relación, no podrá votar. 
- **Votación**: define las votaciones y dentro tiene varias clases con su atributos. Las dos clases principales son las preguntas, las opciones y el voto en sí. 
- **Cabina de votación**: conocida como booth desde el punto del sistema. Es la encargada de a interfaz a la que accede el usuario para realizar la votación de forma sencilla. 
- **Mixnet**: se encarga de la parte criptográfica a la hora de almacenar los votos en la base de datos. Es como una red de computadoras que trabajan juntas (de 1 a n), genera una clave compartida para cifrar los votos y solo se descifra cuando estén todas de acuerdo. 
Para desvincular al voto del votante, cada computadora mezcla los votos que recibe y luego los pasa a la siguiente. Cuando termina, se verifica que ninguna de las computadoras haya alterado los votos y mediante pruebas matemáticas se aseguran de que el orden de las operaciones no afecte los resultados

![imagen](https://github.com/juanlo017/decide-single-tragabuche-I/assets/59439742/5e25adbb-8b11-4abc-afea-50b3c95793f9)

- **Post Procesado**: tras obtener los votos despues del recuento, se genera el resultado según el tipo de votación que se ha realizado. Se aplica las reglas como según si la votación es simple, de paridad, etc. 
- **Visualizar**: Simplemente se encarga de la interfaz para mostrar los resultados obtenidos en el post procesado de una forma que sea facil de entender mediante tablas. 

El esquema siguiente muestra la relación simplificada de cada subsistema: 

![imagen](https://github.com/juanlo017/decide-single-tragabuche-I/assets/59439742/d6e4ded2-4ee5-4aa1-aa36-992e313cae2f)


### Cambios desarrollados en el proyecto:

1. **Traducciones**: Para la implementación de traducciones se han realizado cambios tanto al backend como al frontend para añadir a la pantalla la posibilidad de que se puedan realizar cambios de idioma. Se han implementado una gran cantidad de los mismos, entre ellos encontramos algunos más interesantes como el esperanto o el turco.
2. **Votación Si/No**: La votación si/no resulta bastante auto descriptiva en el título. Para la implementación de este tipo de votación se decidió añadir una posibilidad nueva en la lista de votaciones y la votación cuenta con la peculiaridad de que los campos de respuestas no pueden ser rellenados. Las posibilidades de respuesta se añaden automáticamente al seleccionar el tipo de pregunta que se está realizando. Contar con este tipo de votación resulta de gran ayuda para ciertas preguntas y ahorra tiempo en la realización de las mismas.
3. **PostProcesado de paridad**: El PostProcesado de paridad se realizó en la parte de backend de la aplicación. Este sistema de PostProcesado busca igualar los votos tras los resultados de la votación. Este procesa busca reajustar los resultados de la votación con algún propósito. En algunas ocasiones puede ser con la intención de buscar algún tipo de cuota, pero principalmente se usa con la idea de igualar un resultado cuando la votación inicia de manera dispar. Es decir, cuando una votación ya cuenta con un número de votos antes de iniciarse.
4. **Registro de nuevos usuarios**: El registro de nuevo usuarios se realizó con la intención de permitir a nuevos usuarios darse de alta en el sistema decide. Estos nuevos usuarios rellenarían un formulario con distintos campos para poder ser añadidos a la base de datos general. Donde un administrador los añadiría al censo de una votación para permitirles acceder a la misma. Un sistema para realizar login no requiere ser implementado ya que la pantalla en la que se realizan las votaciones dispone de un sistema de login.
5. **PostProcesado de Borda**: El PostProcesado de borda es notablemente más complejo que el de paridad. No es comúnmente utilizado como PostProcesado ya que es un sistema de votación en sí mismo. El sistema de Borda inicia asignando una serie de puntos a cada opción y ordena las distintas opciones según esta serie de puntos que se les han asignado. Los puntos de cada opción se acumulan a lo largo de todas las votaciones realizadas y la opción ganadora resultará ser la que ha obtenido una mayor puntuación a lo largo del proceso.
6. **Importación de Excel para el censo**: Esta implementación se llevará a cabo debido a lo tedioso que se puede volver el sistema de censo. Con este incremento se pretende facilitar el trabajo de los administradores permitiéndoles añadir directamente el censo de una votación a través de una importación de un archivo de Excel. En este Excel deberán estar añadidos todos los usuarios que vayan a ser añadidos a la votación, así como la propia votación en la que van a estar censados. Con este sistema todos los usuarios serán añadidos sin dificultades más allá de la de realizar el Excel.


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

Proceso de gestión de issues:
   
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

Para el desarrollo de la aplicación, se han usado entornos de desarrollo virtual Python en Ubuntu usando el framework de Django. Cinco miembros del equipo de desarrollo han usado máquinas virtuales a través de la aplicación VirtualBox, usando la ova de Ubuntu proporcionada por la asignatura. En concreto, se han usado las versiones 6.1.48 de virtualbox, en las máquinas virtuales la versión 22.04.3 LTS de Ubuntu, y en la partición la versión 22.04.3 LTS de Ubuntu. También se ha usado para interfaz de programación la aplicación Visual Studio.

En torno a las aplicaciones, se han instalado las siguientes, las cuales están en el archivo requirements.txt:

- Django 4.1: marco de desarrollo web en Python que permite simplificar el desarrollo de aplicaciones. Parte de sus puntos clave es incluir un patrón de diseño Modelo-Vista-Plantilla (MVT), que es una versión del diseño Modelo-Vista-Controlador especifica de Django.
- Pycryptodome 3.15.0: librería de Python que ofrece funciones criptográficas.
- Djangorestframework 3.14.0: extension de Django que facilita el desarrollo de APIs web.
- Django-cors-headers 3.13.0: librería de django que hace más fácil gestionar las solicitudes HTTP en aplicaciones web.
- Request 2.28.1: librería Apache2 para peticiones HTTP escrita en Python
- Django-filter 22.1: librería de Django que permite la creación de filtros en las consultas a la base de datos.
- Pycopg2 2.9.4: controlador para la interacción con PostgreSQL desde un lenguaje de programación Python
- Coverage 6.5.0: herramienta que nos permite medir la cobertura del código en los tests.
- Jsonnet 0.18.0: lenguaje de plantillas para los json.
- Django-nose 1.4.6: extension de Django que permite integrar nose para las pruebas unitarias.
- Django-rest-swagger 2.2.0: herramienta de integración de interfaz Swagger para APIs construidas en Django Rest.
- Selenium 4.7.2: herramienta para automatizar las pruebas web.
- Pynose 1.4.8: test de detección de olores para python.

Y de herramientas se han usado las siguientes:

- Git: para la gestión del código
- Github: para la gestión del código de forma remota
- Ubuntu: como sistema operativo
- Visual Studio: para la interfaz de programación
- Pip: para la gestión del código de paquetes de Python
- Postgres: para la base de datos

Instrucciones para tener un entorno de desarrollo funcional:

1. Instalar Ubuntu, ya sea en máquina virtual con VirtualBox o en una partición
2. Instalar Python 3.10
3. Crear y activar un entorno virtual

     Python3 -m venv egcenv (para crear el entorno virtual)
     Source egcenv/bin/actívate (para activar el entorno virtual)

4. Clonar o descargar el repositorio decide-single-tragabuche-I
5. Instalar las dependencias
Accedemos a la carpeta que contiene el fichero requirements.txt y ejecutamos

     Pip install -r requirements.txt

6. Creamos la base de datos con postgres, creamos un usuario de postgres y una base de datos. A continuación un ejemplo, pero podemos usar el usuario, contraseña y nombre de base de datos que queramos

     sudo su – postgres
     psql -c “create user decideuser with password decidepass123”
     psql -c “create database decidedb owner decideuser”

7. Modificamos el archive local_settings.py para añadir el usuario y la base de datos recién creada. También configurar los puertos y url de ejecución si es necesario.
8. Instalar visual studio para trabajar con el código.
9. Ejecutar la aplicación
Realizamos las migraciones dentro de la carpeta del proyecto

     Python3 manage.py makemigrations
     Python3 manage.py migrate
     Python3 manage.py createsuperuser (para la creación de un superusuario o usuario administrador)

Y ejecutamos la aplicación

     Python3 manage.py runserver


Ejercicio de propuesta de cambio 
=====================================
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

Proponer un cambio en decide se creará una issue en el repositorio y se les añadirán las tags correspondiente a la motivación de tomar dicho cambio sea un bug, mal funcionamiento del sistema, error de config, error en pull request... 
- Se asignan los responsables de resolución y revisión de la issue como viene descrito en el documento de gestión de incidencias y a partir de aquí se gestionan de la misma manera que cualquier issue como descrito en apartados anteriores:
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

Ejemplo de gestión de issue: [#44](https://github.com/juanlo017/decide-single-tragabuche-I/issues/44) , [#64](https://github.com/users/juanlo017/projects/2/views/1?filterQuery=alis&pane=issue&itemId=47887647) [PR #64](https://github.com/juanlo017/decide-single-tragabuche-I/pull/65)


Conclusiones y trabajo futuro
=====================================

Realizar una conclusión de trabajo implica hablar sobre los problemas que hemos tenido a lo largo del proyecto, pero también hablar de los aspectos positivos. 

Gracias a este proyecto hemos obtenido la capacidad de mejorar y realizar cambios en un código heredado, con la dificultad del uso de un lenguaje de programación que ninguno sabia. La falta de experiencia con Django y la necesidad de trabajar en un entorno virtual o partición de Ubuntu, eran aspectos que requerían tiempo y esfuerzo de aprendizaje. 

A pesar de ser un grupo Single, no requiriendo coordinación con otros grupos, si era necesaria entre nosotros, de ahí la importancia de la comunicación interna. La suerte de tener miembros implicados y comprometidos en el proyecto es un aspecto muy positivo para superar estas dificultades. Como se puede comprobar, hemos tenido cerca de 15 reuniones, tanto presenciales como virtuales. Además de realizar al principio una reunión informal lúdica para conocernos entre nosotros y tener un ambiente mas cómodo y de compañerismo. 

Las complicaciones que surgieron con el despliegue de Docker ofreció oportunidades para aprender y mejorar en ese área.

En resumen, el proyecto nos hizo enfrentarnos a desafíos importantes, pero gracias al compañerismo entre los miembros de equipo pudimos acabar con el proyecto. Además de servir como preparación para el mundo laboral, ya que estos casos, pese a no ser completamente realista, por primera vez nos ha dado experiencias mas cercanas a la realidad laboral. 

Concluiremos el documento señalando nuestras propuestas para futuras mejoras. Proponemos la creación de una interfaz de usuario para que puedan observar en que votaciones están censados y cuales de estas votaciones se encuentran activas y proponemos también la adaptación del proyecto a una aplicación móvil.



