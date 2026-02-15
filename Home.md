# Bienvenidos a Cocinafront wiki!

## Integrantes:
- David Elias Forero
- Tomas Hernández
- Zair Montoya
- Miguel Roa

# Historias de Usuario detalladas:

## Funcionalidad CRUD en HU. 11; HU12; HU. 13; HU. 14.

## HU. 11. Miguel Roa 

Como usuario productor de recetas, quiero poder crear una
nueva receta ingresando nombre, ingredientes, pasos de
preparación y tiempo de cocción, para publicar mis recetas y
que otras personas puedan conocerlas.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se debe incluir un campo de texto que permita ingresar información. |
| 2  | El texto ingresado relacionado a ingredientes, pasos de preparación y tiempo de cocción debe quedar asociado al nombre de la receta. |
| 3  | Los ingredientes de una receta no pueden ser nulos (es obligatorio incluir ingredientes). |
| 4  | El tiempo de cocción no puede ser negativo. |

## HU. 12. Miguel Roa 

Como usuario productor de recetas, quiero poder editar recetas
existentes que yo haya publicado previamente para corregir
errores o actualizar ingredientes y procedimientos.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Debe haber un botón con la opción para editar una receta. |
| 2  | No se pueden editar recetas que no pertenezcan al usuario creador. |
| 3  | No se puede dejar una receta sin ningún ingrediente posterior a la actualización de la misma. |

## HU. 13. Miguel Roa 

Como usuario productor de recetas, quiero poder eliminar
recetas que yo haya publicado y ya no me interesan para
mantener únicamente las pertinentes para el público.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Debe haber un botón con la opción para eliminar una receta. |
| 2  | No se pueden eliminar recetas que no pertenezcan al usuario creador. |
| 3  | Antes de eliminar una receta, se debe preguntar al usuario si está seguro de dicha acción. |

## HU. 14. Miguel Roa 

Como usuario productor de recetas, quiero poder listar todas
las recetas que he publicado, para saber qué recetas me faltan
por subir.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben listar todas las recetas existentes que el usuario creador haya creado. |
| 2  | No se pueden listar las recetas eliminadas. |

## Funcionalidad para filtrar por rango calórico

## HU. 15. Miguel Roa 

Como usuario consumidor, quiero filtrar recetas por rango
calórico o contenido proteico para encontrar opciones que se
ajusten a mi dieta.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El rango calórico / protéico no debe ser negativo. |
| 2  | Se deben listar únicamente recetas existentes. |

## Funcionalidad para consultar historial de recetas

## HU. 16. Miguel Roa 

Como usuario consumidor, quiero poder consultar el historial
de recetas que he preparado para poder volver a preparar una
receta que haya hecho en el pasado.



### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se debe mostrar en una lista las recetas que dicho usuario haya preparado con anterioridad. |
| 2  | únicamente se deben mostrar las recetas que aún sigan existiendo. |

## Funcionalidad para creación y autenticación de un perfil

## HU. 17. Miguel Roa 

Como usuario, quiero poder crear un perfil en la aplicación para
poder tener acceso a la publicación de recetas, reseñas y
comentarios.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El nombre de usuario que se digite no puede haber sido escogido previamente por otro usuario. |
| 2  | Al momento de digitar la contraseña, debe tener una longitud mínima de 8 caracteres. |
| 3  | Al momento de digitar la contraseña, esta se debe mostrar de forma incógnita *, y en caso de querer ver la contraseña debe haber un botón que quite el incógnito de dicha contraseña a visible |

## HU. 18. Miguel Roa 

Como usuario, quiero poder registrarme a mi perfil creado en la
aplicación para poder acceder a todas mis recetas y acciones
hechas previamente en el sitio sin que se pierda nada


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | En caso de que la contraseña digitada sea incorrecta, se debe mostrar mensaje al usuario de que no fue posible el acceso. |


## Funcionalidad CRUD en HU. 19; HU. 20; HU. 21; HU. 22:

## HU. 19. David Forero

Como usuario, quiero crear etiquetas sobre categorías de
alimentos para poder asociar cada receta que yo haga con una
de estas etiquetas.



### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El nombre de las etiquetas no puede tener números. |

## HU. 20. David Forero

Como usuario, quiero ver todas las recetas de una etiqueta
específica para encontrar opciones que cumplan ciertos
requisitos dietéticos.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben mostrar únicamente recetas existentes. |

## HU. 21. David Forero

Como usuario productor, quiero poder añadir etiquetas
existentes a una receta creada por mi y que los cambios se vean
reflejados en la base de datos para que los demás puedan acceder a mis recetas de una manera más personalizada.



### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo se puden añadir etiquetas a recetas existentes que hayan sido creadas por dicho usuario creador. |

## HU. 22. David Forero

Como usuario productor, quiero poder eliminar etiquetas
existentes a una receta creada por mi y que los cambios se vean
reflejados en la base de datos para que los demás puedan acceder a mis recetas de una manera más personalizada.




### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo se pueden eliminar etiquetas de una receta existente que haya sido creada por dicho usuario creador. |

## Funcionalidad para Asistente de cocina conversacional (Chatbot)

## HU. 23. David Forero

Como usuario consumidor, quiero preguntarle al asistente IA
cómo sustituir un ingrediente que no tengo para adaptar
recetas según lo que yo tenga disponible.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | La IA debe responder temas únicamente relacionados a cocina. |
| 2  | La IA debe hacer el reemplazo con un ingrediente que sea coherente. |
| 3  | La IA debe dar un ingrediente que exista. |

## HU. 24. David Forero

Como usuario consumidor, quiero pedirle al asistente que me
explique términos culinarios que no entiendo para poder seguir
la receta dada de forma correcta y precisa.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | La IA debe responder temas únicamente relacionados a cocina. |
| 2  | La IA debe suministrar una definición sobre el término consultado. |

## Funcionalidad para listar recetas mejor valoradas

## HU. 25. David Forero

Como usuario consumidor, quiero ver un listado de mis recetas
mejor valoradas para decidir qué cocinar cuando recibo
invitados.


### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben mostrar recetas que sigan existiendo. |
| 2  | Se deben poder listar en menos de 1 segundo. |

