| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear grupo](#crear-grupo---post-appgroup) | POST | `/app/group`
| [Estado documentación](#estado-documentación---get-appgroupgroupstatus) | GET | `/app/group/:group/status`
| [Estado documentación para una empresa](#estado-documentación-para-una-empresa--get-appgroupgrouprequestscompanyvatstatus) | GET | `/app/group/:group/requests/company/:vat/status`

-------------------


### Crear grupo - `POST /app/group`

Crear un grupo dentro de la organización de mi empresa.



##### URL

https://app.dokify.net/app/group

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
organization|string|Id del organizador donde se creará el grupo
name|string|Nombre del grupo a crear
description|string|Descripción del grupo creado

##### Ejemplo Petición

Queremos crear un grupo con nombre 'Centro de Algeciras' en el organizador uid:'3248'.

POST
https://app.dokify.net/app/group/

Parámetros form-data
organization: 3248
name: Centro de Algeciras
description: Descripción

##### Ejemplo Respuesta

HTTP code: `201`

```json
{
    "active": true,
    "can_access_folders": false,
    "category": false,
    "coordinator": null,
    "has_client_relation": null,
    "related_client": null,
    "description": "Descripción",
    "instanceof": "agrupador",
    "is_own": true,
    "kind": null,
    "login_is_coordinator": false,
    "module": null,
    "name": "Centro de Algeciras",
    "num_companies": null,
    "num_employees": null,
    "num_machines": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": "agrupamiento",
        "name": "Centros",
        "route": {
            "name": "organization",
            "params": {
                "organization": 3248
            }
        },
        "type": "organization",
        "uid": 3248,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": false
    },
    "route": null,
    "type": "group",
    "uid": 79794,
    "uuid": null,
    "can_edit_address": false,
    "can_edit_duration": false,
    "start_date": null,
    "end_date": null,
    "about_expire_email_date": null,
    "expired_email_date": null,
    "completed_percentage": 0,
    "address": ""
}
````


-------------------


### Estado documentación - `GET /app/group/:group/status`

Devuelve un listado en formato JSON con el estado de la documentación del grupo.

Datos del estado de la documentación del grupo:
```json
{
    "updated_at": "05/02/2019 13:41:35",
    "updated_at_time": "1549374095",
    "timezone": "UTC",
    "requests_attached": 0,
    "requests_rejected": 0,
    "requests_expired": 11,
    "requests_validated": 59,
    "requests_pending": 64
}
```

##### URL

https://app.dokify.net/app/group/:group/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
group|string|Id del grupo que queremos consultar

##### Ejemplo Petición

Queremos consultar el estado de la documentación del grupo con id `68752`.

GET
https://app.dokify.net/app/group/68752/status

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "updated_at": "05/02/2019 13:41:35",
    "updated_at_time": "1549374095",
    "timezone": "UTC",
    "requests_attached": 0,
    "requests_rejected": 0,
    "requests_expired": 11,
    "requests_validated": 59,
    "requests_pending": 64
}
````

-------------------


### Estado documentación para una empresa- `GET /app/group/:group/requests/company/:vat/status`

Devuelve un listado en formato JSON con el estado de la documentación del grupo.

Datos del estado de la documentación del grupo:
```json
{
    "requests_attached": 4,
    "requests_rejected": 3,
    "requests_expired": 1,
    "requests_validated": 10,
    "requests_pending": 11,
    "ok": 0
}
```

##### URL

https://app.dokify.net/app/group/:group/requests/company/:vat/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
group|string|Id del grupo que queremos consultar
vat|string|CIF de la empresa que queremos consultar

##### Ejemplo Petición

Queremos consultar el estado de la documentación del grupo con id `68752`.

GET
https://app.dokify.net/app/group/68752/requests/company/B123456789/status

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "requests_attached": 0,
    "requests_rejected": 0,
    "requests_expired": 0,
    "requests_validated": 10,
    "requests_pending": 0,
    "ok": 1
}
````