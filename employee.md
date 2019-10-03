| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar empleados](#listar-empleados---get-empleadooffline) | GET | `/employee/offline`
| [Status empleado](#status-empleado) | GET | `employee/:vat/status`
| [Listar asignaciones] (#asignacion-empleado) | GET | `employee/:vat/assignments` 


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

https://dokify.net/app/employee/02880109A/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar el estado de la documentación del empleado con dni `02880109A`

##### Ejemplo Respuesta

HTTP code: `200`

```
[
  {
    "description": null,
    "duration_days": "0",
    "element": {
      "uid": "840792",
      "instanceof": "empleado",
      "name": "FRANCISCO JOSÉ MORA SÁNCHEZ",
      "logo": null
    },
    "group": {
      "uid": "73433",
      "name": "IKEA SAN SEBASTIAN DE LOS REYES",
      "description": ""
    },
    "is_bounce": false,
    "locked": false,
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
    "type": "assignment",
    "uid": 700298309,
    "has_all_documents_valid": 2,
    "bounce": false,
    "can_lock": false,
    "assigned_by_client": false,
    "hide_options": false
  },
  {
    "description": null,
    "duration_days": "0",
    "element": {
      "uid": "840792",
      "instanceof": "empleado",
      "name": "FRANCISCO JOSÉ MORA SÁNCHEZ",
      "logo": null
    },
    "group": {
      "uid": "72109",
      "name": "MANTENIMIENTO EN INSTALACIONES",
      "description": ""
    },
    "is_bounce": false,
    "locked": false,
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
    "type": "assignment",
    "uid": 700298310,
    "has_all_documents_valid": 2,
    "bounce": false,
    "can_lock": false,
    "assigned_by_client": false,
    "hide_options": false
  },
  {
    "description": null,
    "duration_days": "0",
    "element": {
      "uid": "840792",
      "instanceof": "empleado",
      "name": "FRANCISCO JOSÉ MORA SÁNCHEZ",
      "logo": null
    },
    "group": {
      "uid": "72129",
      "name": "SIN RIESGO ESPECIAL",
      "description": ""
    },
    "is_bounce": false,
    "locked": false,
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
    "type": "assignment",
    "uid": 700298311,
    "has_all_documents_valid": -1,
    "bounce": false,
    "can_lock": false,
    "assigned_by_client": false,
    "hide_options": false
  },
  {
    "description": null,
    "duration_days": "0",
    "element": {
      "uid": "840792",
      "instanceof": "empleado",
      "name": "FRANCISCO JOSÉ MORA SÁNCHEZ",
      "logo": null
    },
    "group": {
      "uid": "75348",
      "name": "CAMIÓN CISTERNA",
      "description": ""
    },
    "is_bounce": false,
    "locked": false,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "TIPOS DE MAQUINARIA",
      "route": null,
      "type": null,
      "uid": 2728,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": "assignment",
    "uid": 700299737,
    "has_all_documents_valid": -1,
    "bounce": false,
    "can_lock": false,
    "assigned_by_client": false,
    "hide_options": false
  }
]
```