| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear grupo]() | POST | `/app/group/`
| [Estado documentación](#estado-documentación---get-estadodocumentacion) | GET | `/app/group/:group/status`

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

https://dokify.net/app/group/:group/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
organization|string|Id del organizador donde se creará el grupo
name|string|Nombre del grupo a crear
description|string|Descripción del grupo creado

##### Ejemplo Petición

Queremos crear un grupo con nombre '' ene l organizador uid:''.

POST
https://dokify.net/app/group/

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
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

https://dokify.net/app/group/:group/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
group|string|Id del grupo que queremos consultar

##### Ejemplo Petición

Queremos consultar el estado de la documentación del grupo con id `68752`.

GET
https://dokify.net/app/group/68752/status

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