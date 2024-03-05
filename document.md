| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Subir documento empleado](#subir-documento-empleado---post-appdocumentdocumentidemployeeemployeevat) | POST | `/app/document/:documentid/upload/employee/:employeeVat`
| [Subir documento máquina](#subir-documento-de-máquina---post-appdocumentdocumentidmachinemachinevat) | POST | `/app/document/:documentid/upload/machine/:machineVat`
| [Subir documento empresa](#subir-documento-de-empresa---post-appdocumentdocumentidcompanycompanyvat) | POST | `/app/document/:documentid/upload/company/:companyVat`
| [Solicitar validación urgente](#solicitar-validación-urgente---post-appfileidfileidurgent) | PUT | `/app/fileid/:fileid/urgent`
| [Obtener documento binario empleado](#obtener-documento-binario-empleado---get-appdocumentreqtypeemployeeemployee) | GET | ` /app/document/:reqtype/employee/:employee`
| [Obtener documento binario máquina](#obtener-documento-binario-máquina---get-appdocumentreqtypemachinemachine) | GET | ` /app/document/:reqtype/machine/:machine` |
| [Obtener documento binario empresa](#obtener-documento-binario-empresa---get-appdocumentreqtypecompanycompany) | GET | ` /app/document/:reqtype/company/:company`|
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

### Solicitar validación urgente - `PUT /app/fileid/:fileid/urgent`

Solicitar validación urgente para un file id. El file id es devuelto en el body de la respuesta al subir documentación.

##### URL

https://app.dokify.net/app/fileid/:fileid/urgent

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
fileid|string|Identificador de dokify del documento subido

##### Ejemplo Respuesta

HTTP code: `201`

[]

### Obtener documento binario empleado - `GET /app/document/:reqtype/employee/:vat`

Obtener el documento binario más reciente de un empleado.

##### Autenticación
Requiere autenticación OAuth o JWT

##### URL

https://app.dokify.net/app/document/:reqtype/employee/:vat

##### Parámetros de ruta

Nombre  | Tipo | Descripción
------- | ---- | -----------
reqtype|string|Identificador de dokify del documento
vat|string|DNI del empleado

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
attachment|int|Uid del fichero concreto que se debe obtener. Cuando esté presente en la petición, anulará el efecto del parámetro company si está presente|No
company|string|CIF de la empresa de referencia|No

##### Ejemplo Petición

Queremos obtener el documento binario 'ITA (Informe de Trabajadores en Alta)' más reciente del empleado con DNI 47648646Y cuya empresa referencia es B64350234

GET
https://app.dokify.net/app/document/5141/employee/47648646Y?attachment=29882882


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "type": "ITA (Informe de Trabajadores en Alta)",
    "uploadedAt": "2024-02-20T08:27:20+00:00",
    "issuedAt": "2024-02-20T00:00:00+00:00",
    "expirationAt": "2024-04-05T00:00:00+00:00",
    "status": "Validado",
    "document": "JVBERi0xLjIgCiXi48/TIAoxIDAgb2JqIAo8PCAKL1R5cGUgL0NhdGFsb2cgCi9QYWdlcyAyIDAgUiAKL1BhZ2VNb...",
    "contentType": "application/pdf",
    "fileName": "ITA OT 20022024.pdf"
}
````

##### Ejemplo Respuesta No Encontrado (cuando no se encuentra el empleado, no se encuentra el documento, no se encuentra la empresa referencia o la empresa no es referencia si se ha especificado)

##### Ejemplo Respuesta No Encontrado

HTTP code: `404`

````
[]
````

##### Ejemplo Respuesta Prohibido

HTTP code: `403`

````
{
    "stop": true,
    "message:error": "No tienes acceso a esta página"
}
````

### Obtener documento binario máquina - `GET /app/document/:reqtype/machine/:vat`

Obtener el documento binario más reciente de una máquina.

##### Autenticación
Requiere autenticación OAuth o JWT

##### URL

https://app.dokify.net/app/document/:reqtype/machine/:vat

##### Parámetros de ruta

Nombre  | Tipo | Descripción
------- | ---- | -----------
reqtype|string|Identificador de dokify del documento
vat|string|Matrícula de la máquina

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
attachment|int|Uid del fichero concreto que se debe obtener. Cuando esté presente en la petición, anulará el efecto del parámetro company si está presente|No
company|string|CIF de la empresa de referencia|No

##### Ejemplo Petición

Queremos obtener el documento binario 'Inspección Reglamentaria Periódica (ECA/ITC)' más reciente de la máquina con matrícula 0773400000N000600 cuya empresa referencia es B15076086

GET
https://app.dokify.net/app/document/206/machine/0773400000N000600?attachment=29882882


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "type": "Inspección Reglamentaria Periódica (ECA/ITC)",
    "uploadedAt": "2024-02-20T08:27:20+00:00",
    "issuedAt": "2024-02-20T00:00:00+00:00",
    "expirationAt": "2024-04-05T00:00:00+00:00",
    "status": "Validado",
    "document": "JVBERi0xLjIgCiXi48/TIAoxIDAgb2JqIAo8PCAKL1R5cGUgL0NhdGFsb2cgCi9QYWdlcyAyIDAgUiAKL1BhZ2VNb...",
    "contentType": "application/pdf",
    "fileName": "BP-70C31_20231205_084607.pdf"
}
````

##### Ejemplo Respuesta No Encontrado (cuando no se encuentra la máquina, no se encuentra el documento, no se encuentra la empresa referencia o la empresa no es referencia si se ha especificado)

##### Ejemplo Respuesta No Encontrado

HTTP code: `404`

````
[]
````

##### Ejemplo Respuesta Prohibido

HTTP code: `403`

````
{
    "stop": true,
    "message:error": "No tienes acceso a esta página"
}
````

### Obtener documento binario empresa - `GET /app/document/:reqtype/company/:vat`

Obtener el documento binario más reciente de una empresa.

##### Autenticación
Requiere autenticación OAuth o JWT

##### URL

https://app.dokify.net/app/document/:reqtype/company/:vat

##### Parámetros de ruta

Nombre  | Tipo | Descripción
------- | ---- | -----------
reqtype|string|Identificador de dokify del documento
vat|string|CIF de la empresa

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
attachment|int|Uid del fichero concreto que se debe obtener|No

##### Ejemplo Petición

Queremos obtener el documento binario 'Recibo de pago o certificado del Servicio de prevención Ajeno' más reciente de la empresa con CIF B86311693

GET
https://app.dokify.net/app/document/1791/company/B86311693?attachment=29882882


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "type": "Recibo de pago o certificado del Servicio de prevención Ajeno",
    "uploadedAt": "2024-02-20T08:27:20+00:00",
    "issuedAt": "2024-02-20T00:00:00+00:00",
    "expirationAt": "No Caduca",
    "status": "Validado",
    "document": "JVBERi0xLjIgCiXi48/TIAoxIDAgb2JqIAo8PCAKL1R5cGUgL0NhdGFsb2cgCi9QYWdlcyAyIDAgUiAKL1BhZ2VNb...",
    "contentType": "application/pdf",
    "fileName": "BP-70C31_20231205_084607.pdf"
}
````

##### Ejemplo Respuesta No Encontrado (cuando no se encuentra la empresa o no se encuentra el documento)

##### Ejemplo Respuesta No Encontrado

HTTP code: `404`

````
[]
````

##### Ejemplo Respuesta Prohibido

HTTP code: `403`

````
{
    "stop": true,
    "message:error": "No tienes acceso a esta página"
}
````