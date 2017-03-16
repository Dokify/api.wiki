Cada registro de acceso de empleado a un centro de trabajo lo guardamos como un checkin.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar checkins](#listar-m%C3%A1quinas---get-machineoffline) | GET | `/checkin`
| [Crear checkin](#crear-checkin--post-checkin) | POST | `/checkin`
| [Crear checkin](#crear-checkin--post-qrid) | POST | `/qr/:id`
| [Recuperar un checkin](#recuperar-un-checkin---get-checkinid) | GET | `/checkin/:id`

### Recurso

El checkin está representado por un objeto `JSON`. La variable status representa el estado en el que se encuentra el checkin. [Ver más](https://github.com/Dokify/api/wiki/Checkin-Status)

Ejemplo

````json
{
  
}
````

-------------------

### Listar checkins - `GET /checkin`

Devuelve el número de checkins realizados en los centros de trabajo del usuario vinculado.

##### URL

https://dokify.net/app/checkin

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
count  | string | 'total' 'wrongs' 'valids' - Indica si queremos obtener el número de checkins válidos, no válidos o el total
interval  | [interval_spec](http://php.net/manual/es/dateinterval.construct.php) | Intervalo de tiempo que queremos que tenga en cuenta para obtener los checkins.

##### Ejemplo Petición

Queremos obtener el número total de checkins en un día.

`count=total`
`interval=P1D`

GET
https://dokify.net/app/checkin?interval=P1D&count=total

##### Ejemplo Respuesta

HTTP code: `200`

````

````

-----------

### Crear checkin -`POST /checkin`

Realizar un checkin para un empleado perteneciente a una empresa concreta. El checkin se registrará asociado al usuario que está vinculado a la API.

##### URL

https://dokify.net/app/checkin

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
employee  | string | DNI del empleado del que queremos registrar el acceso.
company  | string | CIF de la empresa para la que trabaja el empleado.

##### Respuesta

Formato: `JSON`

HTTP code: `201`

Header: `Location: /app/checkin/:id`

El objeto JSON devuelto representa el checkin registrado, ver [Recurso.] (#recurso)

**Errores**

Es posible obtener respuesta HTTP code: `403` con los siguiente supuestos:

- La empresa no está registrada en dokify

- El empleado no está registrado en dokify

- El empleado no pertenece a la empresa indicada

##### Ejemplo Petición

POST
https://dokify.net/app/checkin?company=50546166D&employee=79777848W

##### Ejemplo Respuesta

HTTP code: `201`

Header: `Location: /app/checkin/861713`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

-----------------------

### Crear checkin -`POST /qr/:id`

Realizar un checkin para un empleado utilizando el carnet QR generado por dokify. El empleado debe tener todos los documentos válidos para todas las empresas para las que trabaje.
Una vez hayan pasado 3 minutos la siguiente petición registrará el checkout del empleado.

##### URL

https://dokify.net/app/qr/:id

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
id  | string | Id del empleado. La ruta obtenida del carnet QR generado por dokify

##### Respuesta

Formato: `JSON`

HTTP code: `201`

Header: `Location: /app/checkin/:id`

El objeto JSON devuelto representa el checkin registrado, ver [Recurso.] (#recurso)

**Errores**

Es posible obtener respuesta HTTP code: `403` con los siguiente supuestos:

- La empresa no está registrada en dokify

- El empleado no está registrado en dokify

- El empleado no pertenece a la empresa indicada

##### Ejemplo Petición

POST
https://dokify.net/app/qr/678136

##### Ejemplo Respuesta

HTTP code: `201`

Header: `Location: /app/checkin/861713`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

-----------------------

### Recuperar un checkin - `GET /checkin/:id`

Devuelve el recurso `checkin` deseado.

##### URL

https://dokify.net/app/checkin/:id

##### Parámetros

_none_

##### Respuesta

Formato: `JSON`

HTTP code: `200`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

##### Ejemplo Petición

GET
https://dokify.net/app/checkin/861713

##### Ejemplo Respuesta

HTTP code: `200`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)