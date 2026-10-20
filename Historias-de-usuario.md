## Historias de Usuario

| ID | Nombre | Resumen | Detalla | Revisa |
|---|---|---|---|---|
|HU01|Registrar mascota| Como administrador de refugio quiero registrar una mascota con nombre, especie y edad válidos para publicarla como disponible para adopción| Kevin Zambrano | Mauricio Hernández|
|HU02|Gestionar fotos | Como administrador de refugio quiero asociar fotos a una mascota o a un refugio para mostrar su aspecto a los adoptantes | Kevin Zambrano | Mauricio Hernández|
|HU03|Gestionar videos del refugio| Como administrador de refugio quiero cargar videos de mi refugio para que los adoptantes reconozcan las instalaciones | Kevin Zambrano | Mauricio Hernández|
|HU04|Calificar el proceso de adopción| Como adoptante quiero dejar una reseña con una calificación válida de 1 a 5 y un comentario opcional para compartir mi experiencia con el proceso de adopción| Mauricio Hernández |Kevin Zambrano|
|HU05|Registrar adopción| Como administrador de refugio quiero registrar una adopción con fecha, estado, mascota, adoptante y veterinario responsable válidos para formalizar y hacer seguimiento al proceso| Mauricio Hernández |Kevin Zambrano|
|HU06|Registrar devolución de una mascota| Como administrador de refugio quiero registrar la devolución de una mascota adoptada con fecha y motivo para dejar constancia y poder volver a ofrecerla en adopción| Mauricio Hernández |Kevin Zambrano|


## Detalle de las historias de usuario

### HU04 - Calificar el proceso de adopción

| Elemento | Descripción |
|---|---|
| Calificar el proceso de adopción | Como adoptante quiero dejar una reseña con una calificación válida de 1 a 5 y un comentario opcional para compartir mi experiencia con el proceso de adopción. |
| Criterios de aceptación | **1. Crear reseña válida.** Dado un adoptante registrado, cuando envía una calificación entre 1 y 5 (con o sin comentario), entonces la reseña se guarda asociada a ese adoptante y aparece en su lista de reseñas. **2. Calificación inválida o ausente.** Dado un adoptante registrado, cuando envía una calificación menor que 1, mayor que 5 o sin calificación, entonces el sistema rechaza la operación y muestra un mensaje de error. **3. Adoptante inexistente.** Dado un adoptante que no existe, cuando se intenta crear o consultar sus reseñas, entonces el sistema muestra un mensaje de que no fue encontrado. **4. Consultar reseñas.** Dado un adoptante con reseñas, cuando abre su lista, entonces ve todas las que ha dejado y puede abrir el detalle de cada una. **5. Reseña de otro adoptante.** Dada una reseña que pertenece a otro adoptante, cuando se intenta consultarla, editarla o borrarla desde un adoptante distinto, entonces el sistema rechaza la operación y muestra un mensaje de error. **6. Editar reseña.** Dada una reseña propia, cuando el adoptante cambia la calificación o el comentario con valores válidos, entonces los cambios se guardan; si la nueva calificación es inválida, se rechaza el cambio. **7. Borrar reseña.** Dada una reseña propia, cuando el adoptante la elimina, entonces desaparece de su lista de reseñas. |

### HU05 - Registrar adopción

| Elemento | Descripción |
|---|---|
| Registrar adopción | Como administrador de refugio quiero registrar una adopción con fecha, estado, mascota, adoptante y veterinario responsable válidos para formalizar y hacer seguimiento al proceso. |
| Criterios de aceptación | **1. Crear adopción válida.** Dados una mascota disponible, un adoptante y un veterinario existentes, cuando el administrador envía la fecha junto con esos tres datos, entonces la adopción se crea y la mascota deja de estar disponible. **2. Estado por defecto.** Dada una adopción creada sin indicar el estado, cuando se guarda, entonces queda en estado "IN_PROGRESS". **3. Datos obligatorios.** Cuando falta la fecha, la mascota, el adoptante o el veterinario responsable, entonces el sistema rechaza la operación y muestra un mensaje de error indicando el dato que falta. **4. Referencias inexistentes.** Cuando el adoptante o el veterinario indicado no existe, entonces el sistema muestra un mensaje de que no fue encontrado y no crea la adopción. **5. Mascota no disponible.** Dada una mascota que ya no está disponible, cuando se intenta adoptarla, entonces el sistema rechaza la operación y muestra un mensaje de error. **6. Consultar adopciones.** Cuando el administrador abre el listado, entonces ve todas las adopciones registradas y puede abrir el detalle de cada una con su mascota, adoptante y veterinario. **7. Actualizar estado.** Dada una adopción existente, cuando el administrador cambia su estado a uno válido (por ejemplo "APPROVED"), entonces el cambio se guarda; si el estado no es válido, se rechaza. **8. Mascota inmodificable.** Dada una adopción existente, cuando se intenta cambiar la mascota asociada, entonces la adopción conserva la mascota original. **9. Borrar adopción.** Dada una adopción existente, cuando el administrador la elimina, entonces deja de aparecer en el listado. |

### HU06 - Registrar devolución de una mascota

| Elemento | Descripción |
|---|---|
| Registrar devolución de una mascota | Como administrador de refugio quiero registrar la devolución de una mascota adoptada con fecha y motivo para dejar constancia y poder volver a ofrecerla en adopción. |
| Criterios de aceptación | **1. Registrar devolución válida.** Dada una adopción sin devolución registrada, cuando el administrador envía la fecha y el motivo, entonces la devolución queda asociada a esa adopción, la adopción pasa al estado "RETURNED" y la mascota vuelve a estar disponible. **2. Datos obligatorios.** Cuando falta la fecha o el motivo de la devolución, entonces el sistema rechaza la operación y muestra un mensaje de error. **3. Una sola devolución por adopción.** Dada una adopción que ya tiene una devolución registrada, cuando se intenta registrar otra, entonces el sistema rechaza la operación y muestra un mensaje de error. **4. Consultar devolución.** Dada una adopción con devolución, cuando el administrador la abre, entonces ve la fecha y el motivo registrados. **5. Adopción sin devolución.** Dada una adopción sin devolución registrada, cuando se intenta consultar, editar o borrar su devolución, entonces el sistema muestra un mensaje de que no fue encontrada. **6. Editar devolución.** Dada una devolución existente, cuando el administrador cambia la fecha o el motivo con valores válidos, entonces los cambios se guardan; si los datos no son válidos, se rechaza el cambio. **7. Borrar devolución.** Dada una devolución existente, cuando el administrador la elimina, entonces deja de estar asociada a la adopción. |

