# Modelo Conceptual
<img width="1565" height="1039" alt="image" src="https://github.com/user-attachments/assets/d20a69b2-ef3d-4a56-b9a8-049e51d79bf8" />

## Glosario de clases

| Clase | Proposito |
|---|---|
| **Person** | Clase base abstracta que contiene datos de identidad comunes (id, nombre, correo electrónico, teléfono) compartidos por cualquier usuario humano de la plataforma. |
| **Adopter** | Una Persona interesada en adoptar una mascota. Puede solicitar adopciones, reportar actualizaciones sobre una mascota y escribir reseñas. |
| **Veterinarian** | Una Persona con especialidad médica, empleada por un refugio, responsable de los chequeos y de registrar eventos médicos en la vida de las mascotas. |
| **Shelter** | Organización que registra mascotas, gestiona solicitudes de adopción, emplea veterinarios, envía notificaciones y organiza eventos del refugio. |
| **Pet** | Un animal disponible (o previamente disponible) para adopción, con datos biológicos y de comportamiento, un registro de vacunación y un historial de eventos de vida. |
| **VaccinationRecord** | Registro médico que rastrea qué vacunas ha recibido una mascota y su próxima fecha de vencimiento. |
| **LifeEvent** | Un evento relevante en la vida de una mascota (enfermedad, cirugía, accidente, ingreso, etc.), registrado por un veterinario. |
| **Adoption** | El proceso formal que vincula a un adoptante con una mascota, supervisado por un veterinario, que puede derivar en una convivencia de prueba o en una devolución. |
| **TrialCohabitation** | Un período de prueba opcional en el que el adoptante vive con la mascota antes de que se finalice la adopción. |
| **Return** | El registro opcional de una mascota que es devuelta al refugio, con un motivo, cerrando/revirtiendo una adopción. |
| **Review** | Comentarios (calificación + comentario) escritos por un adoptante. |
| **Message** | Una comunicación individual enviada por un adoptante a un refugio. |
| **Notification** | Una alerta automatizada enviada por un refugio a un usuario (ej. recordatorios de vacunación, actualizaciones de citas). |
| **ShelterEvent** | Un evento organizado por un refugio, como una feria de adopción o una campaña de vacunación. |

## Glosario de asociaciones

| Asociacion | Proposito |
|---|---|
| **Shelter 1 ◆— Pet (1..*)** | Un refugio alberga una o más mascotas; cada mascota pertenece exactamente a un refugio. |
| **Shelter 1 ◆— Veterinarian (1..*)** | Un refugio emplea a uno o más veterinarios. |
| **Shelter 1 ◆— Notification (*)** | Un refugio puede enviar cero o muchas notificaciones. |
| **Shelter — ShelterEvent (1..*)** | Un refugio organiza uno o más eventos de refugio. |
| **Pet 1 ◆— VaccinationRecord (1)** | Cada mascota posee exactamente un registro de vacunación. |
| **Pet 1 — LifeEvent (*)** | Una mascota puede tener cero o muchos eventos de vida registrados. |
| **Veterinarian 1 — LifeEvent (*)** | Un veterinario registra cero o muchos eventos de vida en diferentes mascotas. |
| **Adopter 1 — Adoption (*)** | Un adoptante puede tener cero o muchas adopciones a lo largo del tiempo. |
| **Adoption (1) — Pet (1)** | Cada adopción hace referencia exactamente a una mascota. |
| **Adoption (*) — Veterinarian (1)** | Cada adopción es supervisada por exactamente un veterinario; un veterinario puede supervisar muchas adopciones. |
| **Adoption 1 ◆— TrialCohabitation (0..1)** | Una adopción puede, de forma opcional, haber pasado por una convivencia de prueba. |
| **Adoption 1 ◆— Return (0..1)** | Una adopción puede, de forma opcional, terminar en una devolución. |
| **Adopter 1 — Review (*)** | Un adoptante puede escribir cero o muchas reseñas. |
| **Adopter 1 — Message (*)** | Un adoptante puede enviar cero o muchos mensajes a un refugio. |
| **Person ◁— Adopter / Veterinarian** | Adopter y Veterinarian son especializaciones (generalización) de Person. |
# Lista de chequeo del modelo — Adopción de Mascotas

| Elemento | ¿Cumple? |
|---|---|
| Todas las clases tienen al menos un atributo |  Sí |
| Todas las clases tienen como nombre un sustantivo en singular |  Sí |
| Los nombres de todas las clases tienen la inicial en mayúscula |  Sí |
| Si el nombre de la clase es compuesto se usa la notación PascalCase |  Sí  |
| Todos los nombres de los atributos inician en minúscula |  Sí |
| Si el nombre de un atributo es compuesto se usa la notación camelCase |  Sí  |
| Ningún atributo de una clase es de tipo List, Array o similar |  No |
| Si existe una asociación con un extremo de cardinalidad muchos, el nombre de esa asociación está en plural |  Si |
| Si existe una asociación con un extremo de cardinalidad uno, el nombre de esa asociación está en singular | Si |
| No existe una clase central que representa al sistema |  Sí |
## Preguntas para el cliente

1. **Roles de usuario y permisos:** No se mencionan roles de usuario explícitos (admin de `Shelter`, `Veterinarian`, `Adopter`) ni permisos diferenciados — ¿todos los refugios ven los datos de otros refugios, o cada uno es independiente?
2. **Registro de Adopter y alcance de Review:** ¿Los `Adopter` necesitan registro/verificación de identidad antes de adoptar? ¿Las `Review` son solo de mascotas adoptadas exitosamente, o cualquier `Adopter` puede dejar reseña?
3. **Reporte de estadísticas:** ¿Qué debe incluir exactamente el "reporte de estadísticas" (formato, periodicidad, quién lo puede generar)?


