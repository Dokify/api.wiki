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

https://dokify.net/app/employee/02880109A/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar el listado de las asignaciones que tiene el empleado con dni `02880109A`.

##### Ejemplo Respuesta

HTTP code: `200`

```

```