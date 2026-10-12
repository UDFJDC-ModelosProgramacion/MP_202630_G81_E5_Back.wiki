| Entidad/Asociación | Método | Regla | Responsable |
|---|---|---|---|
| Pet | create | Debe existir `shelter` y es obligatorio; `name` y `species` no vacíos; `age` debe ser > 0| Kevin Zambrano |
| Pet | get | `pet` debe existir | Kevin Zambrano |
| Pet | update | `pet` debe existir; si se cambia `age` validar > 0; no se permite reasignar `shelter` desde este método | Kevin Zambrano |
| Pet | delete | No se puede eliminar si tiene `adoptions` o `photos` asociadas | Kevin Zambrano |
| Photo | get | El padre (`pet` o `shelter`) debe existir; `photo` debe pertenecer a ese padre | Kevin Zambrano|
| Photo | update | `photo` debe existir y pertenecer al padre indicado | Kevin Zambrano |
| Photo | delete | `photo` debe existir y pertenecer al padre indicado | Kevin Zambrano |
| Video | create | El `shelter` es obligatorio y debe existir; `url` no vacia | Kevin Zambrano|
| Video | get | El `shelter` debe existir, el video debe pertenecer a ese `shelter`| Kevin Zambrano |
| Video | update | El `video` debe existir y pertenecer al `shelter` indicado | Kevin Zambrano |
| Video | delete | El `video` debe existir y pertenecer al `shelter` indicado | Kevin Zambrano |
| Shelter | create | `name` y `city` no vacíos | Ángela Sofía Puentes|
|Shelter | create| No puede existir ya un refugio con el mismo `name` en la misma `city`| Ángela Sofía Puentes |
| Shelter | get | Lanza excepción si el shelter no existe | Ángela Sofía Puentes|
|Shelter | update| El `shelter` debe existir | Ángela Sofía Puentes |
|Shelter | delete | No se puede eliminar si tiene `pets`, `veterinarians`, `notifications`, `photos`, `videos` o `shelterEvents` | Ángela Sofía Puentes | 
| ShelterEvent | create | El `shelter` debe existir; `title` y `date` obligatorios| Ángela Sofía Puentes|
| ShelterEvent | get | El `shelter` debe existir, el `evento` debe pertenecer a ese `shelter`| Ángela Sofía Puentes|
| ShelterEvent | update | El evento debe existir y pertenecer al `shelter` indicado | Ángela Sofía Puentes|
| ShelterEvent | delete | El evento debe existir y pertenecer al `shelter` indicado | Ángela Sofía Puentes|
| ShelterEvent | delete | No se puede eliminar un evento cuya `date` ya haya pasado | Ángela Sofía Puentes|
| Message | create | El `adopter` debe existir, `content` no vacío; `sentDate` no puede ser una fecha futura| Ángela Sofía Puentes|
| Message | get | El `adopter` debe existir; el mensaje debe pertenecer a ese `adopter`| Ángela Sofía Puentes|
| Message | update | El mensaje debe existir y pertenecer al `adopter` indicado | Ángela Sofía Puentes | 
| Message | delete | No se puede modificar el `content` de un mensaje una vez creado, ya que representa una comunicación que el adoptante ya envió | Ángela Sofía Puentes |
| Message | delete | El mensaje debe existir y pertenecer al `adopter` indicado | Ángela Sofía Puentes |
| Review | create | El `adopter` debe existir; `rating` entre el 1 y 5 | Mauricio Hernandez |
| Review | get | El `adopter` debe existir; la `review` debe pertenecer a ese `adopter` | Mauricio Hernandez |
| Review | update | La `review` debe existir y pertenecer al `adopter` indicado; `rating` entre 1 y 5 | Mauricio Hernandez |
| Review | delete | La `review` debe existir y pertenecer al `adopter` indicado| Mauricio Hernandez|
| Adoption | create | `pet`, `adopter` y `responsibleVeterinarian` deben existir; el `pet` debe estar disponible (`available = true`); al crear se marca `pet.available = false`; `date` obligatoria| Mauricio Hernandez|
|Adoption| get| Excepcion si no existe| Mauricio Hernandez|
|Adoption| update | La `adoption` debe existir; no se permite reasignar `pet` ni `adopter` desde este método; `status` debe ser un valor válido | Mauricio Hernandez | 
| Adoption | delete | `returnRecord` y `trialCohabitation` tienen `cascade = ALL, orphanRemoval` y se eliminan en cascada; al eliminar; si el `pet` no tiene otra adopción activa se restaura `pet.available = true`|Mauricio Hernandez|
|ReturnRecord | create | La `adoption` debe existir y no tener ya un `returnRecord`; `date` y `reason` son obligatorios; al crear se marca `adoption.status = "RETURNED"` y `pet.available = true` | Mauricio Hernandez|
| ReturnRecord | get | La `adoption` debe existir; excepcion si no tiene `returnRecord`| Mauricio Hernandez|
| ReturnRecord | update | La `adoption` y el `returnRecord` deben existir | Mauricio Hernandez |
| ReturnRecord | update | La `adoption` y el `returnRecord` deben existir | Mauricio Hernandez |
| Adopter | create | `name` y `email` obligatorios; `email` no se debe repetir entre adopters | Sharon Castilla|
| Adopter | get | Excepcion si no existe | Sharon Castilla | 
| Adopter | update | El `adopter` debe existir; si cambia el `email`, validar unicidad excluyendo el propio registro | Sharon Castilla | 
| Adopter | delete | No se puede eliminar si tiene `adoptions`, `messages` o `reviews` asociadas| Sharon Castilla |
| TrialCohabitation | create | La `adoption` debe existir y no tener ya un `trialCohabitation`; `startDate` obligatoria; si hay `endDate`, debe ser posterior a `startDate` | Sharon Castilla | 
| TrialCohabitation | get | La `adoption` debe existir; excepcion si no tiene `trialCohabitation` | Sharon Castilla|
| TrialCohabitation | update | La `adoption` y el `trialCohabitation` deben existir | Sharon Castilla |
| TrialCohabitation | delete | La `adoption` y el `trialCohabitation` deben existir | Sharon Castilla |
| Notification | create | El `shelter` debe existir; `channel` debe ser uno de `EMAIL`, `SMS`, `PUSH`; `message` debe ser obligatorio | Sharon Castilla |
| Notification | get | El `shelter` debe existir; la `notification` debe pertenecer a ese `shelter` | Sharon Castilla |
| Notification | update | La `notification` debe existir y pertenecer al `shelter` indicado | Sharon Castilla|
| Notification | delete | La `notification` debe existir y pertenecer al `shelter` indicado | Sharon Castilla|
| Veterinarian | create | `name`, `email` y `specialty` son obligatorios; si se referencia un `shelter`, debe existir | Sneyder Mendez |
| Veterinarian  | get | Excepcion si no existe | Sneyder Mendez | 
| Veterinarian | update | El `veterinarian` debe existir | Sneyder Mendez|
| Veterinarian | delete | No se puede eliminar si tiene `registeredEvents` o `adoptions` asociados | Sneyder Mendez|
| VaccinationRecord | create | El `pet` debe existir y no tener ya un `vaccinationRecord`; `vaccinesApplied` debe ser obligatorio | Sneyder Mendez |
| VaccinationRecord | get | El `pet` debe existir, excepcion si no tiene un `vaccinationRecord` | Sneyder Mendez|
| VaccinationRecord | update | El `pet` y el `vaccinationRecord` deben existir | Sneyder Mendez | 
| VaccinationRecord | delete | El `pet` y el `vaccinationRecord` deben existir | Sneyder Mendez | 
| LifeEvent | create | El `pet` debe existir; si se referencia `veterinarian`, debe existir; `type` y `date` obligatorios | Sneyder Mendez |
| LifeEvent | get | El `pet` debe existir; el `lifeEvent` debe pertenecer a ese `pet`| Sneyder Mendez |
| LifeEvent| update | El `lifeEvent` debe existir y pertenecer al `pet` indicado | Sneyder Mendez |
| LifeEvent| delete | El `lifeEvent` debe existir y pertenecer al `pet` indicado | Sneyder Mendez |
