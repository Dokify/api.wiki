| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Subir documento empleado](#subir-documento-empleado---post-appdocumentdocumentidemployeeemployeevat) | POST | `/app/document/:documentid/employee/:employeeVat`

-------------------


### Subir documento empleado - `POST /app/document/:documentid/employee/:employeeVat`

Crear un grupo dentro de la organización de mi empresa.



##### URL

https://dokify.net/app/document/:documentid/employee/:employeeVat

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
documentid|string|Identificador de dokify del documento
employeeVat|string|DNI del empleado
issuedAt|string|Fecha del documento Formato UTC ISO8601 'Y-m-d\TH:i:sP' 
contentType|string|Extensión del fichero
document|string|Binario del documento codificado en base64
fileName|string (opcional)|Nombre del documento
expireDate|string (opcional)|Fecha de caducidad documento Formato UTC ISO8601 'Y-m-d\TH:i:sP'

##### Ejemplo Petición

Queremos subir el documento 'Reconocimiento médico' al empleado con DNI 51324363R

POST
https://dokify.net/app/document/23/employee/51324363R


##### Ejemplo Respuesta

HTTP code: `201`

[]
