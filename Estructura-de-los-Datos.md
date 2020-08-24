Los datos serán recopilados de un excel con un Google Forms

| Campo | Tipo de Dato | Descripción |
| ----- | ------------ | ----------- |
| correoElectrónico | String | Dirección de correo electrónico para poder comunicarse en caso de error |
| matricula | String (A00000000) | Matrícula, para poder identificar al estudiante |
| nombreCompleto | String | Nombre tal y como aparece en el sistema y debe aparecer en el anuario |
| semestre | int | Semestre de prepa en el que va el alumno (1-6) |
| programa | enum ('PBB', 'PTM', 'PBI') | Programa académico del estudiante |
| frase | String | (Menor a 140 caracteres) Frase que debe aparecer debajo de la foto del anuario | 
| imagen | url | URL a imagen almacenada en Google Drive * |

(*) Deberá ver si debe modificarse la URL de la imagen en el google Spreadsheets para poder incluirse en un `img`. Los requisitos de forma de la imagen están en el documento de la unidad compartida.