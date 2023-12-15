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


# Política de gestión de commits

- Los commits deben ser atómicos, todos los cambios en ese commit representan una única unidad lógica de trabajo que se puede entender y revisar de manera independiente. 
- Antes de aplicar el commit habrá que asegurarse que los cambios funcionan como se espera.
- Debemos hacer uso de .gitignore para evitar incluir en el repositorio remoto los archivos binarios, ficheros de configuración de entornos locales y los archivos de log.

# Política de mensajes de commits

La estructura de mensajes de commit será la siguiente y se escribirá en castellano o en inglés:

**<Tipo>[!]: <Título>**

**[Cuerpo]**
**[Pie]**

Los tipos de commit que utilizamos son los siguientes:

- **feat**: Desarrollo de una nueva funcionalidad
- **fix**: Corrección de alguna funcionalidad
- **docs**: Creación de nuevo documento
- **release**: Despliegue de nueva versión
- **style**: Modificación de hoja de estilos

En caso de que se hayan añadido cambios importantes en el commit, se añadirá el símbolo “**!**” tras el tipo.

El primer carácter del título debe ir en mayúscula.

El cuerpo será opcional y debe describir lo desarrollado y el por qué del commit, pero no el cómo. Las líneas del contenido no deben tener más de 72 carácteres a fin de que no se trunque y se pierda información. Si es más largo habría que incluir saltos de línea de tamaño inferior a esos 72 caracteres.
	
El pie será opcional, aunque recomendable, y hará referencia al issue tratado, así como al estado de éste de la siguiente forma:

**< Tipo > # < Nº issue >**

Siendo el tipo:

- **Refs**: Para referenciar una issue que no está terminada.
- **Fixes**: Para cerrar una issue mediante el commit.



