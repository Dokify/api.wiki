| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar máquinas](#listar-máuinas---get-checkin) | GET | `/machine/offline`
| [Status máquina](#status-maquina) | GET | `/machine/:vat/status`
| [Listar asignaciones](#asignacion-maquina) | GET | `/machine/:vat/assignments` 
| [Información](#datos-asociados) | GET | `/machine/:vat/info` 
| [Documentos](#documentos) | GET | `/machine/:vat/docs`
| [Configuración de clientes](#config-clients) | POST | `/machine/:vat/config-clients`
| [Asignar Grupos](#asignar-grupos---post-appmachinevatassigngroupsgroupgroupid1groupgroupid2) | POST | `/machine/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`
| [Desasignar Grupos](#desasignar-grupos---delete-appmachinevatassigngroupsgroupgroupid1groupgroupid2) | DELETE | `/machine/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`

-------------------

### Listar máquinas - `GET /machine/offline`

Devuelve un listado en formato JSON de las máquinas y los datos más relevantes de cada máquina.

Datos por cada máquina:
````
{
"Id_máquina_dokify":"
    matrícula,
    nombre,
    modelo,
    nº de serie,
    acreditado (0 ó 1)
"
}

Ejemplo:
{
"2745":"
    4857TGP,
    Vehiculo comercial,
    Opel,
    GH65J4GJ9ASR12G,
    0
"
}
``````

##### URL

https://app.dokify.net/app/machine/offline

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
void

##### Ejemplo Petición

Queremos obtener las máquinas de la red de mi empresa, y su estado de acreditación.

GET
https://app.dokify.net/app/machine/offline

##### Ejemplo Respuesta

HTTP code: `200`

````
{
"2745":"
    4857TGP,
    Vehiculo comercial,
    Opel,
    GH65J4GJ9ASR12G,
    0
",
"22071":"
    6258QRT,
    Grúa,
    Volvo,
    132JH798132G8,
    0
",
"23171":"
    7859OIO,
    Camión,
    Volvo,
    5119FSW,
    0
"
}
````

-------------------

### Status máquina - `GET /machine/:vat/status` <a id="status-maquina" />

Devuelve, en formato JSON, el estado de la documentación de la máquina.

##### URL

https://app.dokify.net/app/machine/6305-HSW/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina
client | string | (opcional) CIF de la empresa cliente

##### Ejemplo Petición

Se desea consultar el estado de la documentación de la máquina con matrícula `6305-HSW`

GET `https://app.dokify.net/app/machine/6305-HSW/status`

Se desea consultar el estado de la documentación de la máquina con matrícula `6305-HSW` para el cliente `A00000000`

GET `https://app.dokify.net/app/machine/6305-HSW/status?client=A00000000`

##### Ejemplo Respuesta

HTTP code: `200`

```
{"status":false}
```

-------------------

### Asignaciones de la máquina - `GET /machine/:vat/assignments` <a id="asignacion-maquina" />

Devuelve, en formato JSON, las asignaciones que tiene la máquina.

##### URL

https://app.dokify.net/app/machine/1136-FLZ/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina
client | string | [opcional] CIF del cliente

##### Ejemplo Petición

Se desea consultar el listado de asignaciones que tiene la máquina con matrícula `1136-FLZ`.

GET https://app.dokify.net/app/machine/1136-FLZ/assignments

Queremos el listado de asignaciones de dicha máquina para el cliente con cif A000000000

GET https://app.dokify.net/app/machine/1136-FLZ/assignments?client=A000000000

##### Ejemplo Respuesta

HTTP code: `200`

```
```

-------------------

### Información de máquina - `GET /machine/:vat/info` <a id="datos-asociados" />

Devuelve, en formato JSON, la información de la máquina, incluídos los datos asociados a los anexos.

##### URL

https://app.dokify.net/app/machine/12345ZXC/info

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

##### Ejemplo Petición

Se desea consultar la información de la máquina con matrícula `12345ZXC`.

##### Ejemplo Respuesta

HTTP code: `200`

```
{
   "manufacture":1603152000,
   "model":"123412341234",
   "name":"Mi maquina",
   "plate":"1234ZXC",
   "serial":"123412341234",
   "type":"machine",
   "uid":89506,
   "uuid":"machine-89506",
   "companies":[
      {
         "name":"Dokify Demo","cif":"50546166D"
      },
      {
         "name":"SE\u00d1ALIZACIONES PE\u00d1A, S.L.",
         "cif":"B32271256"
      }
   ],
   "extra_data":[
      {
         "requirement":"Certificado de revisión organismo OCA",
         "issuedAt": "2025-04-22T00:00:00+00:00",
         "expirationAt": "No Caduca",
         "client":"ENAG\u00c1S TRANSPORTE, S.A.U.",
         "owner":"F-Consulting",
         "origin":"CISTERNA",
         "data":{
            "Capacidad":"fconsultin",
            "Tecnología aislamiento":"aksjdfkas98948!!#"
         }
      },
      {
         "requirement":"Certificado de revisión organismo OCA",
         "issuedAt": "2025-04-22T00:00:00+00:00",
         "expirationAt": "No Caduca",
         "client":"ENAG\u00c1S TRANSPORTE, S.A.U.",
         "owner":"ENAG\u00c1S TRANSPORTE, S.A.U.",
         "origin":"CISTERNA",
         "data":{
            "Capacidad":"Holi\u00f1\u00f1\u00f1",
            "Tecnologída aislamiento":"trikitrí"
         }
      }
   ]
}
```

-------------------

### Documentación de la máquina - `GET /machine/:vat/docs` <a id="documentos" />

Devuelve, en formato JSON, todos los tipos de documento que se solicitan a la máquina. Para cada tipo de documento se listan todas las solicitudes con su información (estado, fecha de caducidad, etc.)

##### URL

https://app.dokify.net/app/machine/6305-HSW/docs

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina
only-mandatory | int | (opcional) Valor "1" si queremos sólo los documentos obligatorios.
only-pending | int | (opcional) Valor "1" si queremos sólo los documentos que tenemos pendientes de anexar. En este caso sólo apareceran en el campo "requests" aquellos documentos cuyo campo "status_code" sea "0" (Sin anexar), "3" (Caducado), "4" (Anulado) o en otro estado pero cerca de caducar o validado temporalmente.
only-validated | int | (opcional) Valor "1" si queremos sólo los documentos validados.
upload-date | string | (opcional) Devuelve los documentos con fecha de anexión superior a la aportada. Formato UTC ISO8601 'Y-m-d\TH:i:sP'

##### Ejemplo Petición

Se desea consultar los documentos obligatorios que le faltan por anexar a la máquina con matrícula 6305-HSW.
GET https://dokify.dev/app/machine/6305-HSW/docs?only-mandatory=1&only-pending=1

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "167": {
        "uid": 167,
        "name": "Permiso de Circulacion",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885681180": {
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
                "criteria": "-Se debe adjuntar el permiso de circulación del vehículo",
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
                "name": "Permiso de Circulacion &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Permiso de Circulacion",
                "ok": true,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA"
                ],
                "requirement": null,
                "route": null,
                "short": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "status": "Validado",
                "status_code": 2,
                "trash": false,
                "type": null,
                "uid": "1885681180",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "169": {
        "uid": 169,
        "name": "Inspección Técnica de Vehiculos (ITV)",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885681178": {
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
                "criteria": "-La fecha debe coincidir con la de inicio y fin de la ITV",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": "11/05/2021",
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Inspección Técnica de Vehiculos (ITV) &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Inspección Técnica de Vehiculos (ITV)",
                "ok": true,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA"
                ],
                "requirement": null,
                "route": null,
                "short": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "status": "Validado",
                "status_code": 2,
                "trash": false,
                "type": null,
                "uid": "1885681178",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "170": {
        "uid": 170,
        "name": "Ficha Técnica",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885681177": {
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
                "criteria": "-Debe adjuntarse la ficha técnica del vehículo",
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
                "name": "Ficha Técnica &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Ficha Técnica",
                "ok": true,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA"
                ],
                "requirement": null,
                "route": null,
                "short": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "status": "Validado",
                "status_code": 2,
                "trash": false,
                "type": null,
                "uid": "1885681177",
                "urgent": null,
                "uuid": null
            }
        }
    },
    "171": {
        "uid": 171,
        "name": "Seguro Obligatorio",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": null,
        "route": null,
        "type": null,
        "requests": {
            "1885681179": {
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
                "criteria": "-Será válido subir solamente el recibo de pago del seguro siempre y cuando aparezcan reflejados los datos de la máquina\r\n-Será válida la póliza del seguro más el recibo de pago",
                "date_updated": null,
                "disabled": null,
                "duration": false,
                "element": null,
                "expire": "01/10/2021",
                "extra_info": null,
                "fileId": null,
                "grace_period": 0,
                "group_ref": null,
                "instanceof": null,
                "load": null,
                "manual_conf_expiring": null,
                "name": "Seguro Obligatorio &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Seguro Obligatorio",
                "ok": true,
                "open": null,
                "origin": null,
                "origin_is_handler": null,
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "requirement": null,
                "route": null,
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "status": "Validado",
                "status_code": 2,
                "trash": false,
                "type": null,
                "uid": "1885681179",
                "urgent": null,
                "uuid": null
            }
        }
    }
}
```

-------------------

<h3 id="config-clients"> Configurar clientes - `POST /machine/:vat/config-clients`</h3>

Configurar la visibilidad de clientes para la máquina indicada.

##### URL

https://dokify.dev/app/machine/5968PLN/config-clients

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

#### Ejemplo Petición

Queremos añadir visibilidad para estos clientes:

- clients: ["G02833127", "04431940R", "A30906721"]

POST
https://dokify.dev/app/machine/5968PLN/config-clients?clients[]=G02833127&clients[]=04431940R&clients[]=A30906721

##### Ejemplo Respuesta

HTTP code: `201` si se ha añadido visibilidad para alguno de los clientes.

HTTP code: `200` si los clientes ya tenían visibilidad para esa máquina.

-------------------


### Asignar Grupos - POST `/app/machine/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`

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
      "category": false,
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
      "name": "GETAFE",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 79775,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "10",
      "requests_rejected": "1",
      "requests_expired": "67",
      "requests_validated": "91",
      "requests_pending": "116",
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
      "name": "Centros",
      "route": null,
      "type": null,
      "uid": 3248,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null,
      "notification": null,
      "global_id": null
    },
    "starting_date": null,
    "type": null,
    "uid": 734412228,
    "has_all_documents_valid": -1
}
```

##### URL

https://app.dokify.net/app/machine/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|matrícula de la máquina a la que queremos asignar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos asignar el grupo con id `79775` a la máquina con matrícula `5968PLN`

POST
https://app.dokify.net/app/machine/5968PLN/assign/groups?group[]=79775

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
      "category": false,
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
      "name": "GETAFE",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 79775,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "10",
      "requests_rejected": "1",
      "requests_expired": "67",
      "requests_validated": "91",
      "requests_pending": "116",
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
      "name": "Centros",
      "route": null,
      "type": null,
      "uid": 3248,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null,
      "notification": null,
      "global_id": null
    },
    "starting_date": null,
    "type": null,
    "uid": 734412228,
    "has_all_documents_valid": -1
  }
]
```

---


### Desasignar Grupos - DELETE `/app/machine/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`

Elimina las asignaciones de esos grupos para la máquina indicada.

##### URL

https://app.dokify.net/app/machine/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|matrícula de la máquina a la que queremos desasignar los grupos
group|array|Ids de los grupos que queremos desasignar

##### Ejemplo Petición

Queremos desasignar el grupo con id `79775` a la máquina con matrícula `5968PLN`

DELETE
https://app.dokify.net/app/machine/5968PLN/assign/groups?group[]=79775

##### Ejemplo Respuesta

HTTP code: `204`