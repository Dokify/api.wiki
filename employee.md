| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar empleados](#listar-empleados---get-empleadooffline) | GET | `/employee/offline`
| [Status empleado](#status-empleado) | GET | `employee/:vat/status`
| [Listar asignaciones](#asignacion-empleado) | GET | `employee/:vat/assignments` 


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

https://dokify.net/app/employee/offline

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
void

##### Ejemplo Petición

Queremos obtener los empleados de la red de mi empresa, y su estado de acreditación.

GET
https://dokify.net/app/employee/offline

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

https://dokify.net/app/employee/02880109A/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar el estado de la documentación del empleado con dni `02880109A`

##### Ejemplo Respuesta

HTTP code: `200`

```
{"status":false}
```

-------------------

### Asignaciones del empleado - `GET /employee/:vat/assignments` <a id="asignacion-empleado" />

Devuelve, en formato JSON, las asignaciones que tiene el empleado.

##### URL

https://dokify.net/app/employee/51415702F/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar el listado de las asignaciones que tiene el empleado con dni `51415702F`.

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