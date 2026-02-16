# Bienvenidos a Cocinafront wiki!

## Integrantes:
- David Elias Forero  
- Tomas Hernández  
- Zair Montoya  
- Miguel Roa  

---

# Historias de Usuario detalladas:

---

## Funcionalidad para Lista de Compras

## HU. 1. Tomas Hernández  

Como usuario consumidor, quiero generar automáticamente una lista de compras a partir de una receta elegida para saber exactamente qué comprar.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | La lista debe generarse únicamente con los ingredientes de la receta seleccionada. |
| 2  | No se deben incluir ingredientes duplicados en la lista. |
| 3  | Solo se pueden generar listas de recetas existentes. |

Feature: Generar lista de compras

Scenario: Generación exitosa  
  Given el usuario selecciona una receta existente  
  When genera la lista de compras  
  Then el sistema crea una lista con los ingredientes de la receta  
  And no incluye duplicados  

Scenario: Receta inexistente  
  Given la receta no existe o fue eliminada  
  When intenta generar la lista  
  Then el sistema muestra un mensaje de error  

---

## HU. 2. Tomas Hernández  

Como usuario consumidor, quiero marcar ingredientes como "ya tengo en casa" para que no aparezcan en mi lista de compras y no volverlos a comprar.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El usuario debe poder marcar y desmarcar ingredientes. |
| 2  | Los ingredientes marcados no deben aparecer en la lista final de compras. |
| 3  | Solo se pueden marcar ingredientes que pertenezcan a la lista generada. |

Feature: Marcar ingredientes disponibles

Scenario: Marcado exitoso  
  Given el usuario tiene una lista de compras generada  
  When marca un ingrediente como disponible  
  Then el ingrediente no aparece en la lista final  

Scenario: Intento de marcar ingrediente inexistente  
  Given el ingrediente no pertenece a la lista  
  When intenta marcarlo  
  Then el sistema bloquea la acción  

---

## HU. 3. Tomas Hernández  

Como usuario consumidor, quiero agrupar los ingredientes por categoría (lácteos, carnes, verduras) para hacer más eficiente mi compra en el supermercado.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Los ingredientes deben agruparse por categorías predefinidas. |
| 2  | Solo se deben mostrar ingredientes existentes en la lista. |

Feature: Agrupar ingredientes por categoría

Scenario: Agrupación correcta  
  Given el usuario tiene una lista de compras  
  When solicita agrupar por categoría  
  Then los ingredientes se muestran organizados por tipo  

---

# Funcionalidad para Gestión de Fotos

## HU. 4. Zair Montoya  

Como usuario, quiero subir una foto principal para cada receta que se muestre como portada en los listados.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo se puede asignar una foto principal por receta. |
| 2  | La receta debe existir para poder subir una foto. |

Feature: Subir foto principal

Scenario: Subida exitosa  
  Given el usuario es creador de la receta  
  When sube una foto principal válida  
  Then la imagen se guarda como portada  

---

## HU. 5. Zair Montoya  

Como usuario, quiero añadir múltiples fotos del proceso de preparación para documentar los pasos importantes.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se pueden subir múltiples fotos por receta. |
| 2  | Solo el creador puede añadir fotos. |

Feature: Añadir fotos del proceso

Scenario: Añadir múltiples fotos  
  Given el usuario es creador de la receta  
  When sube varias imágenes  
  Then se almacenan correctamente asociadas a la receta  

---

## HU. 6. Zair Montoya  

Como usuario productor, quiero poder eliminar fotos que haya subido en una receta y no me gusten para no bajar la calidad de la receta que subí al sistema.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo el creador puede eliminar fotos de su receta. |
| 2  | La foto debe existir previamente. |

Feature: Eliminar fotos

Scenario: Eliminación exitosa  
  Given el usuario es creador de la receta  
  When elimina una foto asociada  
  Then la imagen se elimina correctamente  

---

## HU. 7. Zair Montoya  

Como usuario consumidor, quiero poder ver las fotos que se han publicado y anexado a una receta para tener una idea al momento de ir siguiendo la receta.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben mostrar todas las fotos asociadas a la receta existente. |
| 2  | No se deben mostrar fotos eliminadas. |

Feature: Visualizar fotos de receta

Scenario: Visualización correcta  
  Given la receta tiene fotos asociadas  
  When el usuario accede a la receta  
  Then se muestran las imágenes correctamente  

---

# Funcionalidad de Interacción Social

## HU. 8. Zair Montoya  

Como usuario consumidor, quiero calificar recetas con estrellas (1-5) después de prepararlas para recordar cuáles me gustaron más y así, otras personas puedan ver la calificación.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | La calificación debe estar entre 1 y 5. |
| 2  | Solo se pueden calificar recetas existentes. |
| 3  | Un usuario solo puede calificar una vez cada receta. |

Feature: Calificar receta

Scenario: Calificación válida  
  Given el usuario ha preparado la receta  
  When asigna una calificación válida  
  Then la calificación se guarda correctamente  

Scenario: Calificación fuera de rango  
  Given el usuario ingresa una calificación menor a 1 o mayor a 5  
  When intenta enviarla  
  Then el sistema muestra un mensaje de error  

---

## HU. 9. Zair Montoya  

Como usuario consumidor, quiero marcar recetas como favoritas para tener acceso rápido a las que preparo con más frecuencia.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo se pueden marcar recetas existentes. |
| 2  | Se debe poder desmarcar una receta como favorita. |

Feature: Marcar receta como favorita

Scenario: Marcado exitoso  
  Given la receta existe  
  When el usuario la marca como favorita  
  Then queda guardada en su lista de favoritos  

Scenario: Desmarcar favorita  
  Given la receta está marcada como favorita  
  When el usuario la desmarca  
  Then se elimina de su lista de favoritos  

---

## HU. 10. Zair Montoya  

Como usuario consumidor, quiero añadir comentarios a una receta para que otros usuarios puedan leer mis reseñas y realizar una mejor preparación del plato.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El comentario no puede estar vacío. |
| 2  | Solo se pueden comentar recetas existentes. |

Feature: Comentar receta

Scenario: Comentario exitoso  
  Given la receta existe  
  When el usuario escribe un comentario válido  
  Then el comentario se guarda correctamente  

Scenario: Comentario vacío  
  Given el usuario no escribe texto  
  When intenta enviar el comentario  
  Then el sistema muestra un mensaje de error  

---

## Funcionalidad CRUD en HU. 11; HU. 12; HU. 13; HU. 14.

## HU. 11. Miguel Roa 

Como usuario productor de recetas, quiero poder crear una nueva receta ingresando nombre, ingredientes, pasos de preparación y tiempo de cocción, para publicar mis recetas y que otras personas puedan conocerlas.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se debe incluir un campo de texto que permita ingresar información. |
| 2  | El texto ingresado relacionado a ingredientes, pasos de preparación y tiempo de cocción debe quedar asociado al nombre de la receta. |
| 3  | Los ingredientes de una receta no pueden ser nulos (es obligatorio incluir ingredientes). |
| 4  | El tiempo de cocción no puede ser negativo. |

Feature: Crear receta

Scenario: Creación exitosa de receta  
Given el usuario está autenticado  
When ingresa nombre válido, al menos un ingrediente, pasos y tiempo de cocción positivo  
Then la receta se guarda correctamente  
And queda asociada al usuario creador  
And se muestra un mensaje de confirmación  

Scenario: Campos obligatorios vacíos  
Given el usuario está en el formulario de creación  
When intenta guardar la receta con campos vacíos  
Then el sistema muestra un mensaje de error  
And la receta no se guarda  

Scenario: Tiempo de cocción inválido  
Given el usuario está creando una receta  
When ingresa un tiempo negativo o no numérico  
Then el sistema muestra un mensaje de error  
And no permite guardar la receta  

---

## HU. 12. Miguel Roa 

Como usuario productor de recetas, quiero poder editar recetas existentes que yo haya publicado previamente para corregir errores o actualizar ingredientes y procedimientos.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Debe haber un botón con la opción para editar una receta. |
| 2  | No se pueden editar recetas que no pertenezcan al usuario creador. |
| 3  | No se puede dejar una receta sin ningún ingrediente posterior a la actualización de la misma. |

Feature: Editar receta

Scenario: Edición exitosa  
Given el usuario es el creador de la receta  
When modifica los datos con información válida  
Then los cambios se actualizan en la base de datos  
And se muestra un mensaje de confirmación  

Scenario: Usuario no autorizado  
Given el usuario no es el creador de la receta  
When intenta editarla  
Then el sistema bloquea la acción  
And muestra mensaje de acceso denegado  

Scenario: Eliminación total de ingredientes  
Given el usuario está editando su receta  
When elimina todos los ingredientes  
Then el sistema muestra un mensaje de error  
And no permite guardar los cambios  

---

## HU. 13. Miguel Roa 

Como usuario productor de recetas, quiero poder eliminar recetas que yo haya publicado y ya no me interesan para mantener únicamente las pertinentes para el público.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Debe haber un botón con la opción para eliminar una receta. |
| 2  | No se pueden eliminar recetas que no pertenezcan al usuario creador. |
| 3  | Antes de eliminar una receta, se debe preguntar al usuario si está seguro de dicha acción. |

Feature: Eliminar receta

Scenario: Eliminación confirmada  
Given el usuario es el creador de la receta  
When selecciona eliminar y confirma la acción  
Then la receta se elimina del sistema  
And deja de aparecer en los listados  

Scenario: Cancelación de eliminación  
Given el usuario selecciona eliminar  
When cancela la confirmación  
Then la receta permanece en el sistema  

Scenario: Usuario no autorizado  
Given el usuario no es el creador  
When intenta eliminar la receta  
Then el sistema bloquea la acción  

---

## HU. 14. Miguel Roa 

Como usuario productor de recetas, quiero poder listar todas las recetas que he publicado, para saber qué recetas me faltan por subir.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben listar todas las recetas existentes que el usuario creador haya creado. |
| 2  | No se pueden listar las recetas eliminadas. |

Feature: Listar recetas propias

Scenario: Listado correcto  
Given el usuario está autenticado  
When accede a su sección de recetas  
Then se muestran únicamente sus recetas existentes  
And están ordenadas por fecha descendente  

Scenario: Usuario sin recetas  
Given el usuario no ha creado recetas  
When accede al listado  
Then el sistema muestra un mensaje indicando que no tiene recetas  

---

## Funcionalidad para filtrar por rango calórico

## HU. 15. Miguel Roa 

Como usuario consumidor, quiero filtrar recetas por rango calórico o contenido proteico para encontrar opciones que se ajusten a mi dieta.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El rango calórico / protéico no debe ser negativo. |
| 2  | Se deben listar únicamente recetas existentes. |

Feature: Filtrar recetas por rango calórico o proteico

Scenario: Filtro válido  
Given el usuario define un rango mínimo y máximo válido  
When aplica el filtro  
Then se muestran únicamente recetas dentro del rango  

Scenario: Rango inválido  
Given el usuario ingresa un mínimo mayor al máximo  
When aplica el filtro  
Then el sistema muestra un mensaje de error  

Scenario: Sin resultados  
Given no existen recetas dentro del rango definido  
When aplica el filtro  
Then el sistema muestra un mensaje informativo  

---

## Funcionalidad para consultar historial de recetas

## HU. 16. Miguel Roa 

Como usuario consumidor, quiero poder consultar el historial de recetas que he preparado para poder volver a preparar una receta que haya hecho en el pasado.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se debe mostrar en una lista las recetas que dicho usuario haya preparado con anterioridad. |
| 2  | Únicamente se deben mostrar las recetas que aún sigan existiendo. |

Feature: Consultar historial de recetas

Scenario: Consulta exitosa  
Given el usuario ha preparado recetas previamente  
When accede al historial  
Then se muestran únicamente recetas existentes  
And se muestra la fecha de preparación  

Scenario: Sin historial  
Given el usuario no ha preparado recetas  
When accede al historial  
Then el sistema muestra un mensaje indicando que no hay registros  

---

## Funcionalidad para creación y autenticación de un perfil

## HU. 17. Miguel Roa 

Como usuario, quiero poder crear un perfil en la aplicación para poder tener acceso a la publicación de recetas, reseñas y comentarios.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El nombre de usuario que se digite no puede haber sido escogido previamente por otro usuario. |
| 2  | Al momento de digitar la contraseña, debe tener una longitud mínima de 8 caracteres. |
| 3  | Al momento de digitar la contraseña, esta se debe mostrar de forma incógnita *, y en caso de querer ver la contraseña debe haber un botón que quite el incógnito de dicha contraseña a visible. |

Feature: Registro de usuario

Scenario: Registro exitoso  
Given el usuario ingresa un nombre único y contraseña válida  
When envía el formulario  
Then el sistema crea el perfil correctamente  
And muestra mensaje de confirmación  

Scenario: Nombre duplicado  
Given el nombre de usuario ya existe  
When intenta registrarse  
Then el sistema muestra un mensaje de error  

Scenario: Contraseña inválida  
Given la contraseña tiene menos de 8 caracteres  
When intenta registrarse  
Then el sistema muestra un mensaje de error  

---

## HU. 18. Miguel Roa 

Como usuario, quiero poder registrarme a mi perfil creado en la aplicación para poder acceder a todas mis recetas y acciones hechas previamente en el sitio sin que se pierda nada.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | En caso de que la contraseña digitada sea incorrecta, se debe mostrar mensaje al usuario de que no fue posible el acceso. |

Feature: Inicio de sesión

Scenario: Inicio de sesión exitoso  
Given el usuario ingresa credenciales correctas  
When inicia sesión  
Then el sistema permite acceso al panel principal  

Scenario: Contraseña incorrecta  
Given el usuario ingresa contraseña incorrecta  
When intenta iniciar sesión  
Then el sistema muestra un mensaje de error  

Scenario: Demasiados intentos fallidos  
Given el usuario falla 5 intentos consecutivos  
When intenta iniciar sesión nuevamente  
Then la cuenta se bloquea temporalmente  

---

## Funcionalidad CRUD en HU. 19; HU. 20; HU. 21; HU. 22.

## HU. 19. David Forero

Como usuario, quiero crear etiquetas sobre categorías de alimentos para poder asociar cada receta que yo haga con una de estas etiquetas.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | El nombre de las etiquetas no puede tener números. |

Feature: Crear etiquetas

Scenario: Creación exitosa  
Given el usuario ingresa un nombre válido sin números  
When crea la etiqueta  
Then la etiqueta se guarda correctamente  

Scenario: Nombre inválido  
Given el nombre contiene números o está vacío  
When intenta crear la etiqueta  
Then el sistema muestra un mensaje de error  

---

## HU. 20. David Forero

Como usuario, quiero ver todas las recetas de una etiqueta específica para encontrar opciones que cumplan ciertos requisitos dietéticos.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben mostrar únicamente recetas existentes. |

Feature: Ver recetas por etiqueta

Scenario: Consulta válida  
Given existen recetas asociadas a la etiqueta  
When el usuario selecciona la etiqueta  
Then se muestran únicamente recetas existentes asociadas  

Scenario: Sin recetas asociadas  
Given no existen recetas con esa etiqueta  
When se consulta  
Then el sistema muestra un mensaje informativo  

---

## HU. 21. David Forero

Como usuario productor, quiero poder añadir etiquetas existentes a una receta creada por mí y que los cambios se vean reflejados en la base de datos para que los demás puedan acceder a mis recetas de una manera más personalizada.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo se pueden añadir etiquetas a recetas existentes que hayan sido creadas por dicho usuario creador. |

Feature: Añadir etiquetas a receta

Scenario: Asociación exitosa  
Given la receta pertenece al usuario  
When añade una etiqueta existente  
Then la asociación se guarda correctamente  

Scenario: Etiqueta duplicada  
Given la receta ya tiene la etiqueta  
When intenta añadirla nuevamente  
Then el sistema bloquea la acción  

---

## HU. 22. David Forero

Como usuario productor, quiero poder eliminar etiquetas existentes a una receta creada por mí y que los cambios se vean reflejados en la base de datos para que los demás puedan acceder a mis recetas de una manera más personalizada.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Solo se pueden eliminar etiquetas de una receta existente que haya sido creada por dicho usuario creador. |

Feature: Eliminar etiquetas de receta

Scenario: Eliminación exitosa  
Given la receta pertenece al usuario  
When elimina una etiqueta asociada  
Then la asociación se elimina correctamente  

---

## Funcionalidad para Asistente de cocina conversacional (Chatbot)

## HU. 23. David Forero

Como usuario consumidor, quiero preguntarle al asistente IA cómo sustituir un ingrediente que no tengo para adaptar recetas según lo que yo tenga disponible.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | La IA debe responder temas únicamente relacionados a cocina. |
| 2  | La IA debe hacer el reemplazo con un ingrediente que sea coherente. |
| 3  | La IA debe dar un ingrediente que exista. |

Feature: Sustitución de ingredientes con IA

Scenario: Sustitución válida  
Given el usuario pregunta por el reemplazo de un ingrediente  
When la IA responde  
Then sugiere un ingrediente coherente  
And relacionado con cocina  

---

## HU. 24. David Forero

Como usuario consumidor, quiero pedirle al asistente que me explique términos culinarios que no entiendo para poder seguir la receta dada de forma correcta y precisa.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | La IA debe responder temas únicamente relacionados a cocina. |
| 2  | La IA debe suministrar una definición sobre el término consultado. |

Feature: Explicación de términos culinarios

Scenario: Definición válida  
Given el usuario consulta un término culinario  
When la IA responde  
Then proporciona una definición clara  
And relacionada con cocina  

---

## Funcionalidad para listar recetas mejor valoradas

## HU. 25. David Forero

Como usuario consumidor, quiero ver un listado de mis recetas mejor valoradas para decidir qué cocinar cuando recibo invitados.

### Criterios de Aceptación

| Nº | Criterio |
|----|----------|
| 1  | Se deben mostrar recetas que sigan existiendo. |
| 2  | Se deben poder listar en menos de 1 segundo. |

Feature: Listar recetas mejor valoradas

Scenario: Listado correcto  
Given existen recetas con valoraciones  
When el usuario consulta el listado  
Then se muestran ordenadas de mayor a menor calificación  
And solo recetas existentes  