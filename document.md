| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Subir documento empleado](#subir-documento-empleado---post-appdocumentdocumentidemployeeemployeevat) | POST | `/app/document/:documentid/upload/employee/:employeeVat`
| [Subir documento máquina](#subir-documento-de-máquina---post-appdocumentdocumentidmachinemachinevat) | POST | `/app/document/:documentid/upload/machine/:machineVat`
| [Subir documento empresa](#subir-documento-de-empresa---post-appdocumentdocumentidcompanycompanyvat) | POST | `/app/document/:documentid/upload/company/:companyVat`
| [Solicitar validación urgente](#solicitar-validación-urgente---post-appfileidfileidurgent) | PUT | `/app/fileid/:fileid/urgent`

-------------------


### Subir documento empleado - `POST /app/document/:documentid/upload/employee/:employeeVat`

Subir un documento de empleado.

##### URL

https://app.dokify.net/app/document/:documentid/upload/employee/:employeeVat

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
client|string (opcional)|CIF del cliente. Sólo se anexarán los documentos solicitados por dicho cliente.

##### Ejemplo Petición

Queremos subir el documento 'Reconocimiento médico' al empleado con DNI 51324363R

POST
https://app.dokify.net/app/document/23/employee/51324363R


##### Ejemplo Respuesta

HTTP code: `201`

[]


### Subir documento de máquina - `POST /app/document/:documentid/upload/machine/:machineVat`

Subir un documento de máquina.

##### URL

https://app.dokify.net/app/document/:documentid/upload/machine/:machineVat

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
documentid|string|Identificador de dokify del documento
machineVat|string|Matrícula de la máquina
issuedAt|string|Fecha del documento Formato UTC ISO8601 'Y-m-d\TH:i:sP' 
contentType|string|Extensión del fichero
document|string|Binario del documento codificado en base64
fileName|string (opcional)|Nombre del documento
expireDate|string (opcional)|Fecha de caducidad documento Formato UTC ISO8601 'Y-m-d\TH:i:sP'
client|string (opcional)|CIF del cliente. Sólo se anexarán los documentos solicitados por dicho cliente.

##### Ejemplo Petición

Queremos subir el documento 'Ficha Técnica' a la máquina con Matrícula BH2345R

POST
https://app.dokify.net/app/document/170/machine/51324363R


##### Ejemplo Respuesta

HTTP code: `201`

[]


### Subir documento de empresa - `POST /app/document/:documentid/upload/company/:companyVat`

Subir un documento de empresa.

##### URL

https://app.dokify.net/app/document/:documentid/upload/company/:machineVat

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
documentid|string|Identificador de dokify del documento
companyVat|string|CIF de la empresa
issuedAt|string|Fecha del documento Formato UTC ISO8601 'Y-m-d\TH:i:sP' 
contentType|string|Extensión del fichero
document|string|Binario del documento codificado en base64
fileName|string (opcional)|Nombre del documento
expireDate|string (opcional)|Fecha de caducidad documento Formato UTC ISO8601 'Y-m-d\TH:i:sP'
client|string (opcional)|CIF del cliente. Sólo se anexarán los documentos solicitados por dicho cliente.

##### Ejemplo Petición

Queremos subir el documento 'Certificado de estar al corriente de las obligaciones tributarias' a la empresa con CIF E40661795

POST
https://app.dokify.net/app/document/802/company/E40661795


##### Ejemplo Respuesta

HTTP code: `201`

[]

### Solicitar validación urgente - `POST /app/fileid/:fileid/urgent`

Solicitar validación urgente para un file id. El file id es devuelto en el body de la respuesta al subir documentación.

##### URL

PUT
https://app.dokify.net/app/fileid/:fileid/urgent

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
fileid|string|Identificador de dokify del documento subido

##### Ejemplo Respuesta

HTTP code: `201`

[]
