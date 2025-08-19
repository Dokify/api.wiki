| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar empleados](#listar-empleados---get-employeeoffline) | GET | `/employee/offline`
| [Crear empleado](#-dar-de-alta-empleado---post-appemployee) | POST | `/employee` 
| [Actualizar empleado](#-actualizar-empleado---put-appemployeevat) | PUT | `/employee/:vat` 
| [Status empleado](#status-empleado) | GET | `/employee/:vat/status`
| [Listar asignaciones](#asignacion-empleado) | GET | `/employee/:vat/assignments` 
| [Información](#datos-asociados) | GET | `/employee/:vat/info` 
| [Información usando el ID](#datos-asociados-uid) | GET | `/employee/id/:id/info` 
| [Documentos](#documentos) | GET | `/employee/:vat/docs`
| [Información de acceso](#acceso) | GET | `/employee/:vat/access-info/organization/:organization`
| [Configuración de clientes](#config-clients) | POST | `/employee/:vat/config-clients`
| [Enviar a papelera](#trash) | POST | `/employee/:vat/send-trash`
| [Asignar Grupos](#asignar-grupos---post-appemployeevatassigngroupsgroupgroupid1groupgroupid2) | POST | `/employee/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`
| [Desasignar Grupos](#desasignar-grupos---delete-appemployeevatassigngroupsgroupgroupid1groupgroupid2) | DELETE | `/employee/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`
| [Subir foto](#url-10) | POST | `/employee/:vat/image`
| [Listar empleados de una empresa de la red del cliente](#listar-empleados-de-una-empresa-de-la-red-del-cliente---get-appclientsselfcompaniesvatemployees) | GET | `/clients/self/companies/:vat/employees`

-------------------

### Listar empleados - `GET /employee/offline`

Devuelve un listado en formato JSON de los empleados y los datos más relevantes de cada empleado.

Datos por cada empleado:
````
{
"Id_empleado_dokify":"
    nombre y apellidos,
    DNI,
    acreditado (0 ó 1)
"
}

Ejemplo:
{
"12":"
    Ramón García Sánchez,
    50602315F,
    0
"
}
``````

##### URL

https://app.dokify.net/app/employee/offline

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
void

##### Ejemplo Petición

Queremos obtener los empleados de la red de mi empresa, y su estado de acreditación.

GET
https://app.dokify.net/app/employee/offline

##### Ejemplo Respuesta

HTTP code: `200`

````
{
"12":"
    Ramón García Sánchez,
    50602315F,
    0
",
"210":"
    Juan Perez,
    50067954J,
    1
"
}
````

-------------------

### Status empleado - `GET /employee/:vat/status` <a id="status-empleado" />

Devuelve, en formato JSON, el estado de la documentación del empleado.

##### URL

https://app.dokify.net/app/employee/02880109A/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado
client | string | (opcional) CIF de la empresa cliente

##### Ejemplo Petición

Se desea consultar el estado de la documentación del empleado con dni `02880109A`

GET `https://app.dokify.net/app/employee/02880109A/status`

Se desea consultar el estado de la documentación del empleado con dni `02880109A` para el cliente con CIF `A000000000`

GET `https://app.dokify.net/app/employee/02880109A/status?client=A00000000`

##### Ejemplo Respuesta

HTTP code: `200`

```
{"status":false}
```

-------------------

### Asignaciones del empleado - `GET /employee/:vat/assignments` <a id="asignacion-empleado" />

Devuelve, en formato JSON, las asignaciones que tiene el empleado.

##### URL

https://app.dokify.net/app/employee/51415702F/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado
client | string | [opcional] CIF del cliente

##### Ejemplo Petición

Se desea consultar el listado de las asignaciones que tiene el empleado con dni `51415702F`.

GET https://app.dokify.net/app/employee/51415702F/assignments

Queremos el listado de asignaciones de dicho empleado para el cliente con cif A000000000

GET https://app.dokify.net/app/employee/51415702F/assignments?client=A000000000

##### Ejemplo Respuesta

HTTP code: `200`

```
[
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": "workplaces",
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "IKEA SAN SEBASTIAN DE LOS REYES",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 73433,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "0",
      "requests_rejected": "23",
      "requests_expired": "0",
      "requests_validated": "1284",
      "requests_pending": "103",
      "docs_status_updated_at": {
        "date": "2019-05-09 15:19:41.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "CENTROS DE TRABAJO",
      "route": null,
      "type": null,
      "uid": 2723,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700296955,
    "has_all_documents_valid": 2
  },
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": false,
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "MANTENIMIENTO EN INSTALACIONES",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 72109,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "1",
      "requests_rejected": "105",
      "requests_expired": "893",
      "requests_validated": "9542",
      "requests_pending": "367",
      "docs_status_updated_at": {
        "date": "2019-02-06 18:55:56.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "PUESTOS DE TRABAJO",
      "route": null,
      "type": null,
      "uid": 2724,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700296957,
    "has_all_documents_valid": 2
  },
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": false,
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "SIN RIESGO ESPECIAL",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 72129,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "6",
      "requests_rejected": "842",
      "requests_expired": "3147",
      "requests_validated": "45804",
      "requests_pending": "3678",
      "docs_status_updated_at": {
        "date": "2019-02-06 18:56:14.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": true
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "RIESGOS",
      "route": null,
      "type": null,
      "uid": 2725,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700296958,
    "has_all_documents_valid": -1
  }
]
```

-------------------

<h3 id="crearempleado"> Dar de alta empleado - `POST /app/employee`</h3>

Dar de alta un empleado en una empresa. Si ya existe en otra empresa se solicita la transferencia.

##### URL

https://app.dokify.net/app/employee

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
firstname|string|Nombre del empleado
surname|string|Apellido del empleado
vat|string|NIF del empleado
country|string|Identificador del país del empleado. Code number de la ISO 3166, por ejemplo España es 724. http://kirste.userpage.fu-berlin.de/diverse/doc/ISO_3166.html
email|string|Email del empleado (opcional)

#### Ejemplo Petición

Queremos invitar a un empleado con los siguientes datos:

- firstname: Pepe
- surname: Pérez
- vat: 123457890123
- country: 008
- email: prob2an345do12@correo.es

POST
https://app.dokify.net/app/employee

##### Ejemplo Respuesta

HTTP code: `201`

````json
{
    "firstname": "Pepe",
    "surname": "Pérez",
    "vat": "123457890123",
    "country": {
        "name": "Albania",
        "uid": "3"
    },
    "email": "prob2an345do12@correo.es",
    "kind": "new",
    "pending": false
}
````

Datos más relevantes en la respuesta:

**kind** (string): Podrá tener uno de estos 4 valores:

- "new": Si es el empelado es nuevo en el sistema.
- "restore": Si estaba en la papelera de mi empresa y no estaba activo en ninguna otra empresa.
- "transfer": Si el empleado ya existe en el sistema.
- "own": Si este empleado ya estaba activo en mi empresa.

**pending** (boolean): Si el empleado aún no está disponible porque se ha solicitado la transferencia a otra empresa vendrá con el valor 'true'.


-------------------

<h3 id="actualizarempleado"> Actualizar empleado - `PUT /app/employee/:vat`</h3>

Dar de alta un empleado en una empresa. Si ya existe en otra empresa se solicita la transferencia.

##### URL

https://app.dokify.net/app/employee

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
firstname|string|Nombre del empleado
surname|string|Apellido del empleado
vat|string|NIF del empleado
country|string|Identificador del país del empleado. Code number de la ISO 3166, por ejemplo España es 724. http://kirste.userpage.fu-berlin.de/diverse/doc/ISO_3166.html
email|string|Email del empleado (opcional)

#### Ejemplo Petición

Queremos invitar a un empleado con los siguientes datos:

- firstname: Pepe
- surname: Pérez
- vat: 123457890123
- country: 008
- email: prob2an345do12@correo.es

POST
https://app.dokify.net/app/employee

##### Ejemplo Respuesta

HTTP code: `201`

````json
{
    "firstname": "Pepe",
    "surname": "Pérez",
    "vat": "123457890123",
    "country": {
        "name": "Albania",
        "uid": "3"
    },
    "email": "prob2an345do12@correo.es",
    "kind": "new",
    "pending": false
}
````

Datos más relevantes en la respuesta:

**kind** (string): Podrá tener uno de estos 4 valores:

- "new": Si es el empelado es nuevo en el sistema.
- "restore": Si estaba en la papelera de mi empresa y no estaba activo en ninguna otra empresa.
- "transfer": Si el empleado ya existe en el sistema.
- "own": Si este empleado ya estaba activo en mi empresa.

**pending** (boolean): Si el empleado aún no está disponible porque se ha solicitado la transferencia a otra empresa vendrá con el valor 'true'.

-------------------

### Información de empleado - `GET /employee/:vat/info` <a id="datos-asociados" />

Devuelve, en formato JSON, la información del empleado, incluídos los datos asociados a los anexos.

##### URL

https://app.dokify.net/app/employee/58978568T/info

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar la información del empleado con dni `58978568T`.

##### Ejemplo Respuesta

HTTP code: `200`

```
{
   "firstname":"Pablo",
   "logo":false,
   "name":"Pablo Prueba",
   "route":{
      "name":"employee",
      "params":{
         "employee":25791
      }
   },
   "type":"employee",
   "uid":25791,
   "uuid":"employee-25791",
   "vat":"58978568T",
   "companies":[
      {
         "name":"Empresa Prueba",
         "cif":"B06582753"
      }
   ],
   "extra_data":[
      {
         "requirement":"Formaci\u00f3n PRL Puesto de Trabajo",
         "client":"Gestion@te",
         "origin":"Mensajero",
         "data":{
            "Dato 01":"01 \u00f1apa",
            "Dato 02":"02",
            "Dato 03":"03"
         },
         "owner":"Empresa Prueba"
      }
   ]
}
```

-------------------

### Información de empleado - `GET /employee/id/:id/info` <a id="datos-asociados-uid" />

Devuelve, en formato JSON, la información del empleado, incluídos los datos asociados a los anexos.

##### URL

https://app.dokify.net/app/employee/id/25791/info

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
id | string | Identificador de dokify del empleado

##### Ejemplo Petición

Se desea consultar la información del empleado con dni `58978568T`.

##### Ejemplo Respuesta

HTTP code: `200`

```
{
   "firstname":"Pablo",
   "logo":false,
   "name":"Pablo Prueba",
   "route":{
      "name":"employee",
      "params":{
         "employee":25791
      }
   },
   "type":"employee",
   "uid":25791,
   "uuid":"employee-25791",
   "vat":"58978568T",
   "companies":[
      {
         "name":"Empresa Prueba",
         "cif":"B06582753"
      }
   ],
   "extra_data":[
      {
         "requirement":"Formaci\u00f3n PRL Puesto de Trabajo",
         "client":"Gestion@te",
         "origin":"Mensajero",
         "data":{
            "Dato 01":"01 \u00f1apa",
            "Dato 02":"02",
            "Dato 03":"03"
         },
         "owner":"Empresa Prueba"
      }
   ]
}
```

-------------------

### Documentación del empleado - `GET /employee/:vat/docs` <a id="documentos" />

Devuelve, en formato JSON, todos los tipos de documento que se solicitan al empleado. Para cada tipo de documento se listan todas las solicitudes con su información (estado, fecha de caducidad, etc.)

##### URL

https://app.dokify.net/app/employee/51415702F/docs

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | NIF del empleado
only-mandatory | int | (opcional) Valor "1" si queremos sólo los documentos obligatorios.
only-pending | int | (opcional) Valor "1" si queremos sólo los documentos que tenemos pendientes de anexar. En este caso sólo apareceran en el campo "requests" aquellos documentos cuyo campo "status_code" sea "0" (Sin anexar), "3" (Caducado), "4" (Anulado) o en otro estado pero cerca de caducar o validado temporalmente.
only-validated | int | (opcional) Valor "1" si queremos sólo los documentos validados.
upload-date | string | (opcional) Devuelve los documentos con fecha de anexión superior a la aportada. Formato UTC ISO8601 'Y-m-d\TH:i:sP'

##### Ejemplo Petición

Se desea consultar los documentos obligatorios que le faltan por anexar al empleado con nif 51415702F.
GET https://app.dokify.net/app/empleado/51415702F/docs?only-mandatory=1&only-pending=1

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "5": {
        "uid": 5,
        "name": "Justificante de informacion de riesgos del puesto de trabajo",
        "description": "Documento que firma el trabajador, donde certifica que está informado de los riesgos que tiene su puesto de trabajo. Al anexarlo, indica como Fecha de documento la fecha en la que firmó el trabajador.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885559471": {
                "allowed_formats": [],
                "attach_multiple": null,
                "attachment": null,
                "auto_organization": null,
                "can_preview": null,
                "can_urgent": null,
                "certification": null,
                "checked": null,
                "class": null,
                "company_owner": {
                    "has_partner": true,
                    "is_own": true,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "name": "IKEA IBÉRICA S.A.",
                    "type": "company",
                    "uid": "102782",
                    "vat": "A28812618"
                },
                "company_ref": null,
                "company_ref_names": null,
                "criteria": "<p>-Debe estar firmado por el empleado</p>\r\n<p>-La fecha debe coincidir con la del documento</p>\r\n<p>-En el caso de empleados de ETT, deber&aacute; indicarse la empresa usuaria en el documento</p>",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": false,
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Justificante de informacion de riesgos del puesto de trabajo &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Justificante de informacion de riesgos del puesto de trabajo",
                "ok": false,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "requirement": null,
                "route": null,
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "status": "Sin anexar",
                "status_code": 0,
                "trash": false,
                "type": null,
                "uid": "1885559471",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "7": {
        "uid": 7,
        "name": "Certificado de Entrega de Equipos de Protección Individual",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885559470": {
                "allowed_formats": [],
                "attach_multiple": null,
                "attachment": null,
                "auto_organization": null,
                "can_preview": null,
                "can_urgent": null,
                "certification": null,
                "checked": null,
                "class": null,
                "company_owner": {
                    "has_partner": true,
                    "is_own": true,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "name": "IKEA IBÉRICA S.A.",
                    "type": "company",
                    "uid": "102782",
                    "vat": "A28812618"
                },
                "company_ref": null,
                "company_ref_names": null,
                "criteria": "<p>- Debe estar firmado por el empleado.</p>\r\n<p>- La fecha debe coincidir con la del documento.</p>\r\n<p>- Se debe entregar los equipos de protecci&oacute;n individual que aparecen en la Evaluaci&oacute;n de riesgos, para poder revisar el certificado debe estar validada con anterioridad dicha Evaluaci&oacute;n de riesgos.</p>\r\n<p>- Para su revisi&oacute;n se debe tener en cuenta los riesgos y m&aacute;quinas asignados al trabajador.</p>\r\n<p>- En caso de no necesitar en los centros del cliente el listado de epis que aparece en la evaluaci&oacute;n, el t&eacute;cnico deber&aacute; especificarlo en un documento firmado por &eacute;l mismo o por el responsable de la empresa.</p>\r\n<p>- En el caso de empleados de ETT, deber&aacute; indicarse la empresa usuaria en el documento.</p>",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": false,
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Certificado de Entrega de Equipos de Protección Individual &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Certificado de Entrega de Equipos de Protección Individual",
                "ok": false,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "requirement": null,
                "route": null,
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "status": "Sin anexar",
                "status_code": 0,
                "trash": false,
                "type": null,
                "uid": "1885559470",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "23": {
        "uid": 23,
        "name": "Reconocimiento Médico",
        "description": "Documento con el examen médico que se realiza para averiguar el estado de salud del empleado, orientado a prevenir los riesgos laborales. El reconocimiento médico será el adecuado al puesto de trabajo de que se trate.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885559468": {
                "allowed_formats": [],
                "attach_multiple": null,
                "attachment": null,
                "auto_organization": null,
                "can_preview": null,
                "can_urgent": null,
                "certification": null,
                "checked": null,
                "class": null,
                "company_owner": {
                    "has_partner": true,
                    "is_own": true,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "name": "IKEA IBÉRICA S.A.",
                    "type": "company",
                    "uid": "102782",
                    "vat": "A28812618"
                },
                "company_ref": null,
                "company_ref_names": null,
                "criteria": "- El documento debe ser emitido por un SPA, entidad sanitaria o similar y debe estar firmado por el facultativo que realiza el reconocimiento, conteniendo los protocolos aplicados. \r\n- Se aceptan renuncias siempre que estén firmadas por el trabajador. No se aceptan citaciones ni aptos provisionales.\r\n- En caso de tener algún riesgo o maquinaria asignada no se aceptaran renuncias.",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": false,
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Reconocimiento Médico &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Reconocimiento Médico",
                "ok": false,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "requirement": null,
                "route": null,
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "status": "Sin anexar",
                "status_code": 0,
                "trash": false,
                "type": null,
                "uid": "1885559468",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "3541": {
        "uid": 3541,
        "name": "Formacion de Riesgos del Puesto",
        "description": "Formación de Riesgos Laborales que recibe el trabajador al entrar en una empresa, adecuado y específico para el puesto de trabajo que va a desempeñar. Al anexarlo, indica como Fecha de documento la fecha de la formación.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885559469": {
                "allowed_formats": [],
                "attach_multiple": null,
                "attachment": null,
                "auto_organization": null,
                "can_preview": null,
                "can_urgent": null,
                "certification": null,
                "checked": null,
                "class": null,
                "company_owner": {
                    "has_partner": true,
                    "is_own": true,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "name": "IKEA IBÉRICA S.A.",
                    "type": "company",
                    "uid": "102782",
                    "vat": "A28812618"
                },
                "company_ref": null,
                "company_ref_names": null,
                "criteria": "- Debe ser una formación adecuada a la actividad asignada en dokify , contener el temario del curso o especificar claramente la formación del mismo y estar firmada por el técnico de prevención que lo imparte, indicando su nombre y apellidos, excepto en el caso de los SPAs u organismos autorizados, que se darán por validas firmas sin necesidad de nombre y apellidos.\r\n- La fecha debe coincidir con la de realización del curso.\r\n- Se darán por válidas las siguientes formaciones\r\n   - Formación impartida por la propia empresa/SPA/SPP/SPM, según el art. 19 de la LPRL, debe indicarse en el documento el nombre de la misma.\r\n   - 2º ciclo de 20 horas según el convenio de la empresa (Construcción, Metal, ...)\r\n   - 2º ciclo de formación específico (6 horas) según el convenio de la empresa (Construcción, Metal, ...), siempre que se anexe junto con el 2º ciclo de 20 horas o bien el nivel básico de PRL (50/60 horas).",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": false,
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Formacion de Riesgos del Puesto &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Formacion de Riesgos del Puesto",
                "ok": false,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "requirement": null,
                "route": null,
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "status": "Sin anexar",
                "status_code": 0,
                "trash": false,
                "type": null,
                "uid": "1885559469",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "17369": {
        "uid": 17369,
        "name": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885559467": {
                "allowed_formats": [],
                "attach_multiple": null,
                "attachment": null,
                "auto_organization": null,
                "can_preview": null,
                "can_urgent": null,
                "certification": null,
                "checked": null,
                "class": null,
                "company_owner": {
                    "has_partner": true,
                    "is_own": true,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "name": "IKEA IBÉRICA S.A.",
                    "type": "company",
                    "uid": "102782",
                    "vat": "A28812618"
                },
                "company_ref": null,
                "company_ref_names": null,
                "criteria": "-Debe anexarse cumplimentada la plantilla disponible en dokify",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": false,
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; CENTROS DE TRABAJO &laquo; IKEA SAN SEBASTIAN DE LOS REYES",
                "nick": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA",
                "ok": false,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "IKEA SAN SEBASTIAN DE LOS REYES",
                    "CENTROS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "requirement": null,
                "route": null,
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; CENTROS DE TRABAJO &laquo; IKEA SAN SEBASTIAN DE LOS REYES",
                "status": "Sin anexar",
                "status_code": 0,
                "trash": false,
                "type": null,
                "uid": "1885559467",
                "urgent": null,
                "uuid": null
            }
        }
    }
}
```

-------------------

### Información de acceso de empleado - `GET /employee/:vat/access-info/organization/:organization` <a id="acceso" />

Devuelve, en formato JSON, la información de acceso del empleado, incluídas las asignaciones para ese organizador.

##### URL

https://app.dokify.net/app/employee/17745735Q/access-info/organization/10379

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado
organization | integer | Identificador del organizador

##### Ejemplo Petición

Se desea consultar la información del empleado con dni `17745735Q` para el organizador `10379`

##### Ejemplo Respuesta

HTTP code: `200`

```
{
  "employee": {
    "name": "Daniel",
    "surname": "Aznar Maldonado",
    "full_name": "Daniel Aznar Maldonado",
    "vat": "17745735Q"
  },
  "date": "12-07-2021",
  "external_visit": false,
  "companies": [
    {
      "vat": "B50903780",
      "name": "Arainstall",
      "assignments": [
        {
          "uid": "190674",
          "name": "CLASE B1",
          "description": " - Manejo de equipos no productivos: servicios generales, limpieza, jardinería, servicio de alimentación, embalaje manual, personalización, manipuladores de chatarra o residuos.\r\n\r\n- Trabajos de oficinas (Informática, administración, etc)"
        }
      ]
    }
  ],
  "valid": true,
  "expiration_date": "15/08/2021"
}
```

-------------------

<h3 id="config-clients"> Configurar clientes - `POST /employee/:vat/config-clients`</h3>

Configurar la visibilidad de clientes para el empleado indicado.

##### URL

https://app.dokify.net/app/employee/55555333/config-clients

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

#### Ejemplo Petición

Queremos añadir visibilidad para estos clientes:

- clients: ["G02833127", "04431940R", "A30906721"]

POST
https://app.dokify.net/app/employee/55555333/config-clients?clients[]=G02833127&clients[]=04431940R&clients[]=A30906721

##### Ejemplo Respuesta

HTTP code: `201` si se ha añadido visibilidad para alguno de los clientes

HTTP code: `200` si los clientes ya tenían visibilidad para ese empleado

-------------------

<h3 id="trash"> Enviar a papelera - `POST /employee/:vat/send-trash`</h3>

Enviar un empleado a la papelera

##### URL

https://app.dokify.net/app/employee/55555333/send-trash

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

#### Ejemplo Petición

POST
https://app.dokify.net/app/employee/55555333/send-trash

##### Ejemplo Respuesta

HTTP code: `200` si se ha enviado correctamente a la papelera

-------------------

### Asignar Grupos - POST `/app/employee/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`

Devuelve un listado en formato JSON de las asignaciones realizadas que incluye los datos más relevantes de cada asignación.

Datos por cada asignación:
```json
{
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": "activity",
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "has_shared_requirements": null,
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "ALQUILER DE VEHÍCULOS/EQUIPOS",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 81118,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "2",
      "requests_rejected": "0",
      "requests_expired": "2",
      "requests_validated": "1",
      "requests_pending": "3",
      "docs_status_updated_at": {
        "date": "2021-08-06 09:00:57.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false,
      "in_progress": true
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "ACTIVIDADES",
      "route": null,
      "type": null,
      "uid": 3353,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null,
      "notification": null,
      "global_id": null
    },
    "starting_date": null,
    "type": null,
    "uid": 734412227,
    "has_all_documents_valid": -1
}
```

##### URL

https://app.dokify.net/app/employee/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|DNI del empleado al que queremos asignar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos asignar el grupo con id `81118` al empleado con dni `55555333`

POST
https://app.dokify.net/app/employee/55555333/assign/groups?group[]=81118

##### Ejemplo Respuesta

HTTP code: `200`

```json
[
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": "activity",
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "has_shared_requirements": null,
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "ALQUILER DE VEHÍCULOS/EQUIPOS",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 81118,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "2",
      "requests_rejected": "0",
      "requests_expired": "2",
      "requests_validated": "1",
      "requests_pending": "3",
      "docs_status_updated_at": {
        "date": "2021-08-06 09:00:57.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false,
      "in_progress": true
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "ACTIVIDADES",
      "route": null,
      "type": null,
      "uid": 3353,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null,
      "notification": null,
      "global_id": null
    },
    "starting_date": null,
    "type": null,
    "uid": 734412227,
    "has_all_documents_valid": -1
  }
]
```
-------------------

### Desasignar Grupos - DELETE `/app/employee/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`

Elimina la asignación de esos grupos para el empleado indicado.

##### URL

https://app.dokify.net/app/employee/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|DNI del empleado al que queremos asignar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos desasignar el grupo con id `81118` al empleado con dni `55555333`

DELETE
https://app.dokify.net/app/employee/55555333/assign/groups?group[]=81118

##### Ejemplo Respuesta

HTTP code: `204`

---

##### URL

https://app.dokify.net/app/employee/55555333/image

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado
{"image": "base64Image"} | json | Contenidode la imagen codificada en base64 enviada como contenido json en el body de la petición

#### Ejemplo Petición

POST
https://app.dokify.net/app/employee/55555333/image

{
"image": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABAQMAAAAl21bKAAAAA1BMVEUAAACnej3aAAAAAXRSTlMAQObYZgAAAApJREFUCNdjYAAAAAIAAeIhvDMAAAAASUVORK5CYII="
}

##### Ejemplo Respuesta

HTTP code: `201` si se ha subido correctamente la foto del empleado

-------------------

### Listar empleados de una empresa de la red del cliente - `GET /app/clients/self/companies/:vat/employees`

Devuelve un listado en formato JSON de los empleados de una de las empresas de mi red

Datos por cada empleado:
```json
{
    "firstname": "Luis",
    "surname": "Jiménez Bravo",
    "vat": "14567894D"
}
```

##### URL

https://app.dokify.net/app/clients/self/companies/:vat/employees

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|int|El cif de la empresa
page|int|Paginación:Nº de página, empieza en 0
size|int|Paginación:Nº de elementos por página, por defecto 10
q|string|Búsqueda: Permite filtrar por nombre y apellidos del empleado

##### Ejemplo Petición

GET https://app.dokify.net/app/clients/self/companies/Q5205989E/employees?size=1&page=0

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "links": [
        {
            "rel": "first",
            "href": "https://dokify.dev/app/clients/self/companies/Q5205989E/employees?size=1&page=0"
        },
        {
            "rel": "self",
            "href": "https://dokify.dev/app/clients/self/companies/Q5205989E/employees?size=1&page=0"
        },
        {
            "rel": "last",
            "href": "https://dokify.dev/app/clients/self/companies/Q5205989E/employees?size=1&page=1"
        }
    ],
    "data": [
        {
            "firstname": "Luis",
            "surname": "Jiménez Bravo",
            "vat": "44923333D"
        }
    ],
    "page": {
        "size": 1,
        "totalElements": 2,
        "totalPages": 2,
        "number": 0
    }
}
```

