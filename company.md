| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Asignar Grupos](#asignar-grupos---get-empleadooffline) | POST | `/app/company/{CIF}/assign/groups?group[]=ID_GRUPO1&group[]=ID_GRUPO2`


-------------------


### Asignar Grupos - `POST /app/company/{CIF}/assign/groups?group[]=ID_GRUPO1&group[]=ID_GRUPO2`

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
        "category": "clients",
        "company": null,
        "coordinator": null,
        "has_client_relation": null,
        "related_client": null,
        "description": "Prueba",
        "instanceof": null,
        "is_own": null,
        "kind": null,
        "login_is_coordinator": null,
        "module": null,
        "name": "Cliente Prueba Gregorio",
        "num_companies": null,
        "num_employees": null,
        "num_machines": null,
        "organization": null,
        "route": null,
        "type": "group",
        "uid": 68022,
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
        "requests_rejected": "0",
        "requests_expired": "1",
        "requests_validated": "17",
        "requests_pending": "13",
        "docs_status_updated_at": {
            "date": "2019-02-05 05:02:13.000000",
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
        "name": "Clientes",
        "route": null,
        "type": null,
        "uid": 1181,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 699893359,
    "has_all_documents_valid": -1
}
```

##### URL

https://dokify.net/app/company/{cif}/assign/groups?group[]={group-id}

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
cif|string|CIF de la empresa a la que queremos asginar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos asignar el grupo con id `68022` a la empresa con cif `N3870474H`

POST
https://dokify.net/app/company/N3870474H/assign/groups?group[]=68022

##### Ejemplo Respuesta

HTTP code: `200`

```json
[{
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
        "active": true,
        "can_access_folders": null,
        "category": "clients",
        "company": null,
        "coordinator": null,
        "has_client_relation": null,
        "related_client": null,
        "description": "Prueba",
        "instanceof": null,
        "is_own": null,
        "kind": null,
        "login_is_coordinator": null,
        "module": null,
        "name": "Cliente Prueba Gregorio",
        "num_companies": null,
        "num_employees": null,
        "num_machines": null,
        "organization": null,
        "route": null,
        "type": "group",
        "uid": 68022,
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
        "requests_rejected": "0",
        "requests_expired": "1",
        "requests_validated": "17",
        "requests_pending": "13",
        "docs_status_updated_at": {
            "date": "2019-02-05 05:02:13.000000",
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
        "name": "Clientes",
        "route": null,
        "type": null,
        "uid": 1181,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 699893359,
    "has_all_documents_valid": -1
}]
````