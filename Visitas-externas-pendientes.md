Antes de que una persona que no forma parte de la red de CAE  de la empresa acceda a un centro de trabajo podemos planificar dicha visita y dar de alta a la persona que visitará el centro para que se registre en el sistema, enviarle el QR de acceso y suba la documentación necesaria.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listado visitas pendientes](#) | GET | `/app/...`
| [Eliminar visita pendiente](#eliminar-visita-pendiente---delete-appexternal-visitscheduledschedule-visit) | DELETE | `/app/external-visit/scheduled/:schedule-visit`
| [Reenviar email](#) | POST | `/app/...`
| [Enviar QR de visita](#) | POST | `/app/...`
| [Registrar Visita pendientes](#) | POST | `/app/...`

-----------

### Eliminar visita pendiente - `DELETE /app/external-visit/scheduled/:schedule-visit`

Realizar una visita externa para una persona no registrada en dokify para un centro de trabajo concreto. La visita externa se registrará asociada al usuario que está vinculado a la API.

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