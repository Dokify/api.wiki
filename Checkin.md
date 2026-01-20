Cada registro de acceso de empleado a un centro de trabajo lo guardamos como un checkin.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar checkins](#listar-m%C3%A1quinas---get-machineoffline) | GET | `/checkin`
| [Crear checkin](#crear-checkin--post-checkin) | POST | `/checkin`
| [Crear checkin](#crear-checkin--post-qrid) | POST | `/qr/:id`
| [Recuperar un checkin](#recuperar-un-checkin---get-checkinid) | GET | `/checkin/:id`
| [Resumen de checkins](#resumen-de-checkins---get-checkinsummary) | GET | `/checkin/summary`

### Recurso

El checkin está representado por un objeto `JSON`. La variable status representa el estado en el que se encuentra el checkin. [Ver más](https://github.com/Dokify/api/wiki/Checkin-Status)

Ejemplo

````json
{
  "uid": 861713,
  "type": "checkin",
  "checkin_profile": 78981,
  "checkin_date": 1437651270,
  "employee": {
    "address": null,
    "alerts": null,
    "birth": null,
    "can_suggest": null,
    "checkbox": null,
    "checkin": null,
    "companies": null,
    "completed": null,
    "connection": null,
    "contact": null,
    "country": null,
    "docs": null,
    "email": null,
    "firstname": null,
    "gender": null,
    "in_trash": null,
    "instanceof": null,
    "is_login": null,
    "is_own": null,
    "kind": null,
    "location": null,
    "logo": null,
    "manager": null,
    "mobile": null,
    "module": null,
    "name": "Fulanito Pérez",
    "nif": null,
    "ok": null,
    "phone": null,
    "postal": null,
    "professional_category": null,
    "progress": null,
    "requests": null,
    "route": null,
    "secretaryemail": null,
    "signup_at": null,
    "ss_number": null,
    "state": null,
    "suitable": null,
    "surname": null,
    "town": null,
    "transferable": null,
    "trash_companies": null,
    "type": null,
    "uid": 694161,
    "unit": null,
    "uuid": null,
    "vat": "79777848W"
  },
  "company": {
    "activity": null,
    "address": null,
    "agreement": null,
    "alerts": null,
    "checkbox": null,
    "commercial": null,
    "completed": null,
    "connection": null,
    "contact": null,
    "contracts": null,
    "country": null,
    "cp": null,
    "env": null,
    "exports": null,
    "has_transfer_pending": null,
    "in_trash": null,
    "instanceof": null,
    "invoices_count": null,
    "is_client": null,
    "is_contract": null,
    "is_corporation": null,
    "is_direct_client": null,
    "is_login": null,
    "is_own": null,
    "kind": null,
    "labels": null,
    "legal_rep": null,
    "license": null,
    "locale": null,
    "logo": null,
    "min_app_version": null,
    "module": null,
    "name": "Dokify Demo",
    "network": null,
    "ok": null,
    "progress": null,
    "read_only": null,
    "requests": null,
    "shortname": null,
    "state": null,
    "town": null,
    "type": null,
    "uid": 5,
    "uuid": null,
    "validation_config": null,
    "vat": "50546166D",
    "visible": null,
    "num_works": null
  },
  "checkout_profile": null,
  "checkout_date": null,
  "machine": null,
  "completed": false,
  "user_address": "",
  "owner": {
    "activity": null,
    "address": null,
    "agreement": null,
    "alerts": null,
    "checkbox": null,
    "commercial": null,
    "completed": null,
    "connection": null,
    "contact": null,
    "contracts": null,
    "country": null,
    "cp": null,
    "env": null,
    "exports": null,
    "has_transfer_pending": null,
    "in_trash": null,
    "instanceof": null,
    "invoices_count": null,
    "is_client": null,
    "is_contract": null,
    "is_corporation": null,
    "is_direct_client": null,
    "is_login": null,
    "is_own": null,
    "kind": null,
    "labels": null,
    "legal_rep": null,
    "license": null,
    "locale": null,
    "logo": null,
    "min_app_version": null,
    "module": null,
    "name": "Dokify Demo",
    "network": null,
    "ok": null,
    "progress": null,
    "read_only": null,
    "requests": null,
    "shortname": null,
    "state": null,
    "town": null,
    "type": null,
    "uid": 5,
    "uuid": null,
    "validation_config": null,
    "vat": "50546166D",
    "visible": null,
    "num_works": null
  },
  "user": {
    "uid": 55261,
    "username": "pdelmoral",
    "name": "Pablo ",
    "surname": "del Moral",
    "email": "pdelmoral@dokify.net",
    "address": ""
  },
  "location": [],
  "user_checkout": [],
  "duration": null,
  "status": 2
}
````

-------------------

### Listar checkins - `GET /checkin`

Devuelve el número de checkins realizados en los centros de trabajo del usuario vinculado.

##### URL

https://app.dokify.net/app/checkin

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
https://app.dokify.net/app/checkin?interval=P1D&count=total

##### Ejemplo Respuesta

HTTP code: `200`

````
23
````

-----------

### Crear checkin -`POST /checkin`

Realizar un checkin para un empleado perteneciente a una empresa concreta. El checkin se registrará asociado al usuario que está vinculado a la API.

##### URL

https://app.dokify.net/app/checkin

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
https://app.dokify.net/app/checkin?company=50546166D&employee=79777848W

##### Ejemplo Respuesta

HTTP code: `201`

Header: `Location: /app/checkin/861713`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

-----------------------

### Crear checkin -`POST /qr/:id`

Realizar un checkin para un empleado utilizando el carnet QR generado por dokify. El empleado debe tener todos los documentos válidos para todas las empresas para las que trabaje.
Una vez hayan pasado 3 minutos la siguiente petición registrará el checkout del empleado.

##### URL

https://app.dokify.net/app/qr/:id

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
https://app.dokify.net/app/qr/678136

##### Ejemplo Respuesta

HTTP code: `201`

Header: `Location: /app/checkin/861713`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

-----------------------

### Recuperar un checkin - `GET /checkin/:id`

Devuelve el recurso `checkin` deseado.

##### URL

https://app.dokify.net/app/checkin/:id

##### Parámetros

_none_

##### Respuesta

Formato: `JSON`

HTTP code: `200`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

##### Ejemplo Petición

GET
https://app.dokify.net/app/checkin/861713

##### Ejemplo Respuesta

HTTP code: `200`

Objeto JSON recurso checkin, ver [Recurso.] (#recurso)

-----------------------

### Resumen de checkins - `GET /checkin/summary`

Devuelve un listado paginado con la información de las entradas y salidas de los empleados en los centros de trabajo durante un período de tiempo.

##### URL

https://app.dokify.net/app/checkin/summary

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
start_date  | string | Fecha inicial del período  (obligatorio, formato ISO 8601)
end_date  | string | Fecha final del período  (obligatorio, formato ISO 8601)
contract_vat  | string | CIF de la empresa del empleado (opcional)
page  | integer | Página del listado a la que se quiere acceder (opcional, por defecto 1)
size  | integer | Número de registros devueltos en cada página (opcional, por defecto 10)

##### Respuesta

Formato: `JSON`

HTTP code: `200`

Objeto JSON con los enlaces a otras páginas (links), los recursos devueltos (data) y la información de paginación (page).

##### Ejemplo Petición

GET
https://app.dokify.net/app/checkin/summary?start_date=2025-12-01&end_date=2026-01-31&contract_vat=Z12345678&page=1&size=10

##### Ejemplo Respuesta

HTTP code: `200`
````json
{
    "links": [
        {
            "rel": "first",
            "href": "https://dokify.dev/app/checkin/summary?start_date=2025-12-01&end_date=2026-01-31&contract_vat=Z12345678&page=0&size=10"
        },
        {
            "rel": "self",
            "href": "https://dokify.dev/app/checkin/summary?start_date=2025-12-01&end_date=2026-01-31&contract_vat=Z12345678&page=1&size=10"
        },
        {
            "rel": "next",
            "href": "https://dokify.dev/app/checkin/summary?start_date=2025-12-01&end_date=2026-01-31&contract_vat=Z12345678&page=2&size=10"
        },
        {
            "rel": "last",
            "href": "https://dokify.dev/app/checkin/summary?start_date=2025-12-01&end_date=2026-01-31&contract_vat=Z12345678&page=9&size=10"
        }
    ],
    "data": [
        {
            "company_vat": "A98765432",
            "company_name": "Supermercado Global",
            "employee_vat": "30238588M",
            "employee_companies_vats": "Z12345678",
            "employee_companies_names": "Reparaciones Paco",
            "employee_name": "Pepe Pérez Fernández",
            "checkin_date": "2026-01-14 05:03:00",
            "checkout_date": "2026-01-14 09:02:00",
            "seconds_in_workplace": "14343",
            "checkin_status": "22",
            "user_checkin": "usuarioseguridad",
            "user_checkout": "usuarioseguridad",
            "workplace_name": "Centro Madrid",
            "workplace_address": "Avenida sin nombre, 13",
            "workplace_area": "NORTE"
        },
        ....
    ],
    "page": {
        "size": 10,
        "totalElements": 91,
        "totalPages": 10,
        "number": 1
    }
}
````