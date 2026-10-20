## Historias de Usuario

| ID | Nombre | Resumen | Detalla | Revisa |
|---|---|---|---|---|
|HU01|Registrar mascota| Como administrador de refugio quiero registrar una mascota con nombre, especie y edad válidos para publicarla como disponible para adopción| Kevin Zambrano | Mauricio Hernández|
|HU02|Gestionar fotos | Como administrador de refugio quiero asociar fotos a una mascota o a un refugio para mostrar su aspecto a los adoptantes | Kevin Zambrano | Mauricio Hernández|
|HU03|Gestionar videos del refugio| Como administrador de refugio quiero cargar videos de mi refugio para que los adoptantes reconozcan las instalaciones | Kevin Zambrano | Mauricio Hernández|
|HU04|Calificar el proceso de adopción| Como adoptante quiero dejar una reseña con una calificación válida de 1 a 5 y un comentario opcional para compartir mi experiencia con el proceso de adopción| Mauricio Hernández |Kevin Zambrano|
|HU05|Registrar adopción| Como administrador de refugio quiero registrar una adopción con fecha, estado, mascota, adoptante y veterinario responsable válidos para formalizar y hacer seguimiento al proceso| Mauricio Hernández |Kevin Zambrano|
|HU06|Registrar devolución de una mascota| Como administrador de refugio quiero registrar la devolución de una mascota adoptada con fecha y motivo para dejar constancia y poder volver a ofrecerla en adopción| Mauricio Hernández |Kevin Zambrano|


## Detalle de historias de usuario

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>HU04 - Calificar el proceso de adopción</h2>

Elemento | Descripción
-- | --
Calificar el proceso de adopción | Como adoptante quiero dejar una reseña con una calificación válida de 1 a 5 y un comentario opcional para compartir mi experiencia con el proceso de adopción.
Criterios de aceptación | 1. Crear reseña válida.<br>Dado un adoptante registrado, cuando envía una calificación entre 1 y 5 (con o sin comentario), entonces la reseña se guarda asociada a ese adoptante y se muestra en su lista de reseñas.<br><br>2. Calificación inválida o ausente.<br>Dado un adoptante registrado, cuando envía una calificación menor que 1, mayor que 5 o sin calificación, entonces el sistema rechaza la operación y muestra un mensaje de error indicando que la calificación no es válida.<br><br>3. Adoptante inexistente.<br>Dado un adoptante que no existe, cuando se intenta crear o consultar sus reseñas, entonces el sistema muestra un mensaje de que el adoptante no fue encontrado.<br><br>4. Consultar reseñas.<br>Dado un adoptante con reseñas, cuando abre su lista de reseñas, entonces ve todas las que ha dejado, y puede abrir el detalle de cada una.<br><br>5. Reseña de otro adoptante.<br>Dada una reseña que pertenece a otro adoptante, cuando se intenta consultarla, editarla o borrarla desde un adoptante distinto, entonces el sistema rechaza la operación y muestra un mensaje de error.<br><br>6. Editar reseña.<br>Dada una reseña propia, cuando el adoptante cambia la calificación (válida) o el comentario, entonces los cambios se guardan y se reflejan en la lista; si la nueva calificación es inválida, se rechaza el cambio.<br><br>7. Borrar reseña.<br>Dada una reseña propia, cuando el adoptante la elimina, entonces desaparece de su lista de reseñas.

</body></html><!--EndFragment-->
</body>
</html>


