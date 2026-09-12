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
| Shelter | get | excepcion si o existe | Ángela Sofía Puentes|
|Shelter | update| El `shelter` debe existir | Ángela Sofía Puentes |
|Shelter | delete | No se puede eliminar si tiene `pets`, `veterinarians`, `notifications`, `photos`, `videos` o `shelterEvents` | Ángela Sofía Puentes | 
| ShelterEvent | create | El `shelter` debe existir; `title` y `date` obligatorios| Ángela Sofía Puentes|
| Shelterevent | get | El `shelter` debe existir, el `evento` debe pertenecer a ese `shelter`| Ángela Sofía Puentes|
| ShelterEvent | update | El evento debe existir y pertenecer al `shelter` indicado | Ángela Sofía Puentes|
| ShelterEvent | delete | El evento debe existir y pertenecer al `shelter` indicado | Ángela Sofía Puentes|
| Message | create | El `adopter` debe existir, `content` no vacío; `sentDate` no puede ser una fecha futura| Ángela Sofía Puentes|
| Message | get | El `adopter` debe existir; el mensaje debe pertenecer a ese `adopter`| Ángela Sofía Puentes|
| Message | update | El mensaje debe existir y pertenecer al `adopter` indicado | Ángela Sofía Puentes | 
| Message | delete | El mensaje debe existir y pertenecer al `adopter` indicado | Ángela Sofía Puentes |
| Review | create | El `adopter` debe existir; `rating` entre el 1 y 5 | Mauricio Hernandez |
| Review | get | El `adopter` debe existir; la `review` debe pertenecer a ese `adopter` | Mauricio Hernandez |
| Review | update | La `review` debe existir y pertenecer al `adopter` indicado; `rating` entre 1 y 5 | Mauricio Hernandez |
| Review | delete | La `review` debe existir y pertenecer al `adopter` indicado| Mauricio Hernandez|
| Adoption | create | `pet`, `adopter` y `responsibleVeterinarian` deben existir; el `pet` debe estar disponible (`available = true`); al ccrear se marca `pet.available = false`; `date` obligatoria| Mauricio Hernandez|
|Adoption| get| Excepcion si no existe| Mauricio Hernandez|

