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