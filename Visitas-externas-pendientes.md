Antes de que una persona que no forma parte de la red de CAE  de la empresa acceda a un centro de trabajo podemos planificar dicha visita y dar de alta a la persona que visitará el centro para que se registre en el sistema, enviarle el QR de acceso y suba la documentación necesaria.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listado visitas pendientes](#) | GET | `/app/...`
| [Eliminar visita pendiente](#eliminar-visita-pendiente---delete-appexternal-visitscheduledschedule-visit) | DELETE | `/app/external-visit/scheduled/:schedule-visit`
| [Reenviar email](#reenviar-email-de-visita---post-appexternal-visitscheduledschedule-visitresend-email) | POST | `/app/external-visit/scheduled/:schedule-visit/resend-email`
| [Enviar QR de visita](#enviar-qr-de-visita---post-appexternal-visitscheduledschedule-visitsend-qr) | POST | `/app/external-visit/scheduled/:schedule-visit/send-qr`
| [Registrar visita pendiente](#registrar-visita---post-appexternal-visitscheduledschedule-visit) | POST | `/app/external-visit/scheduled/:schedule-visit`

-----------

### Eliminar visita pendiente - `DELETE /app/external-visit/scheduled/:schedule-visit`

Eliminar una visita externa pendiente.

##### URL

https://app.dokify.net/app/external-visit/scheduled/:schedule-visit

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
schedule-visit  | string | Identificador numérico de la visita externa pendiente.

##### Posibles respuestas

* Visita externa pendiente eliminada correctamente

Formato: `JSON`

HTTP code: `204`
````json

````

* La visita externa pendiente ya había sido eliminada

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "Schedule visit already deleted",
    "field_errors": []
}
````

* No se ha encontrado ninguna visita externa pendiente con este identificador

Formato: `JSON`

HTTP code: `404`
````json
{
    "status": 404,
    "global_error": "No se ha encontrado la visita.",
    "field_errors": []
}
````

* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json

````

-----------

### Enviar QR de visita - `POST /app/external-visit/scheduled/:schedule-visit/send-qr`

Enviar un email con el carnet QR a la persona que tiene la visita externa pendiente.

##### URL

https://app.dokify.net/app/external-visit/scheduled/:schedule-visit/send-qr

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
schedule-visit  | string | Identificador numérico de la visita externa pendiente.

##### Posibles respuestas

* Se ha enviado correctamente el qr a la persona que tiene la visita externa pendiente.

Formato: `JSON`

HTTP code: `204`
````json

````

* No se ha encontrado ninguna visita externa pendiente con este identificador

Formato: `JSON`

HTTP code: `404`
````json
{
    "status": 404,
    "global_error": "No se ha encontrado la visita.",
    "field_errors": []
}
````

* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json

````

-----------

### Reenviar email de visita - `POST /app/external-visit/scheduled/:schedule-visit/resend-email`

Enviar un email a la persona que tiene la visita externa pendiente para que inicie el proceso de registro.

##### URL

https://app.dokify.net/app/external-visit/scheduled/:schedule-visit/resend-email

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
schedule-visit  | string | Identificador numérico de la visita externa pendiente.

##### Posibles respuestas

* Se ha enviado correctamente el email a la persona que tiene la visita externa pendiente.

Formato: `JSON`

HTTP code: `204`
````json

````

* La visita externa pendiente ya ha sido iniciada

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "La visita ya está en curso.",
    "field_errors": []
}
````

* No se ha encontrado ninguna visita externa pendiente con este identificador

Formato: `JSON`

HTTP code: `404`
````json
{
    "status": 404,
    "global_error": "No se ha encontrado la visita.",
    "field_errors": []
}
````

* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json

````

-----------

### Registrar visita - `POST /app/external-visit/scheduled/:schedule-visit`

Registrar la visita de la persona que tiene la visita externa pendiente.

##### URL

https://app.dokify.net/app/external-visit/scheduled/:schedule-visit

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
schedule-visit  | string | Identificador numérico de la visita externa pendiente.

##### Posibles respuestas

* Se ha registrado correctamente la visita de la persona que tiene la visita externa pendiente.

Formato: `JSON`

HTTP code: `201`
````json

````

* La visita externa pendiente aún no ha sido iniciada por el visitante

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "La visita está pendiente de registro.",
    "field_errors": []
}
````

* La visita externa pendiente ya se ha completado

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "La visita ya se ha completado.",
    "field_errors": []
}
````

* No se ha encontrado ninguna visita externa pendiente con este identificador

Formato: `JSON`

HTTP code: `404`
````json
{
    "status": 404,
    "global_error": "No se ha encontrado la visita.",
    "field_errors": []
}
````

* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json

````