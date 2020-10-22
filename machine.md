| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar máquinas](#listar-máuinas---get-checkin) | GET | `/machine/offline`
| [Status máquina](#status-maquina) | GET | `/machine/:vat/status`
| [Listar asignaciones](#asignacion-maquina) | GET | `machine/:vat/assignments` 
| [Info/Datos asociados](#datos-asociados) | GET | `machine/:vat/info` 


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

-------------------

### Status máquina - `GET /machine/:vat/status` <a id="status-maquina" />

Devuelve, en formato JSON, el estado de la documentación de la máquina.

##### URL

https://dokify.net/app/machine/6305-HSW/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

##### Ejemplo Petición

Se desea consultar el estado de la documentación de la máquina con matrícula `6305-HSW`

##### Ejemplo Respuesta

HTTP code: `200`

```
{"status":false}
```

-------------------

### Asignaciones de la máquina - `GET /machine/:vat/assignments` <a id="asignacion-maquina" />

Devuelve, en formato JSON, las asignaciones que tiene la máquina.

##### URL

https://dokify.net/app/machine/1136-FLZ/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

##### Ejemplo Petición

Se desea consultar el listado de asignaciones que tiene la máquina con matrícula `1136-FLZ`.

##### Ejemplo Respuesta

HTTP code: `200`

```
```

-------------------

### Información de máquina - `GET /machine/:vat/info` <a id="datos-asociados" />

Devuelve, en formato JSON, la información de la máquina, incluídos los datos asociados a los anexos.

##### URL

https://dokify.net/app/machine/12345ZXC/info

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
   "model":"asdfqwer123",
   "name":"MAQUINA DE EJEMPLO",
   "plate":"12345ZXC",
   "serial":"qwerasdf123",
   "type":"machine",
   "uid":89505,
   "uuid":"machine-89505",
   "extra_data":{
      "Declaración de conformidad CE\/Adecuación R.D. 1215\/97":{
         "VESTAS EÓLICA, SAU":{
            "Puente grúa":{
               "da001":"4",
               "da002":"5"
            }
         },
         "DHL EXEL SUPPLY CHAIN SPAIN SLU":{
            "APILADOR":{
               "da001":"1",
               "da002":"2",
               "da003":"3"
            }
         }
      }
   }
}
```