| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar empleados](#listar-empleados---get-checkin) | GET | `/machine/offline`


-------------------

### Listar empleados - `GET /empleado/offline`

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

https://dokify.net/app/machine/offline

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
void

##### Ejemplo Petición

Queremos obtener las máquinas de la red de mi empresa, y su estado de acreditación.

GET
https://dokify.net/app/machine/offline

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

