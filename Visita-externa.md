Cada registro de acceso en un centro de trabajo de una persona que no forma parte de la red de CAE de la empresa lo guardamos como una visita externa.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear visita externa](#crear-visita-externa-post-checkin) | POST | `/app/external-visit/create`

-----------

### Crear visita externa - `POST /app/external-visit/create`

Realizar una visita externa para una persona no registrada en dokify para un centro de trabajo concreto. La visita externa se registrará asociada al usuario que está vinculado a la API.

##### URL

https://app.dokify.net/app/external-visit/create

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
employee  | int | (Opcional) Uid del empleado si ya existiera en dokify.
name  | string | Nombre de la persona que accederá al centro.
surname  | string | Apellido de la persona que accederá al centro.
vat  | string | NIF de la persona que accederá al centro.
country  | int | Uid del país al que pertenece la persona que accederá al centro.
workplace_label_required  | int | (0 o 1) Indica si el centro de trabajo requiere que se elija una etiqueta.
workplace_required  | int | (0 o 1) Indica si se requiere centro de trabajo.
workplace  | int | Uid del centro de trabajo.
workplace_label  | int | Uid de la etiqueta que corresponda para la actividad que desempeñará la persona que accederá al centro.
email  | string | Email de la persona que accederá al centro.
description  | string | (Opcional) Motivo de la visita.
send_email  | int | (0 o 1) Indica si se quiere enviar un email a la persona que accederá al centro con el QR de acceso a los centros.
visit_to  | string | Nombre de la persona a la que se visitará en el centro.
has_associate_vehicle  | int | (0 o 1) Indica si la persona que accederá al centro lo hace con un vehículo.
vehicle_plate  | string | Matrícula del vehículo de la persona que accederá al centro.
company_name  | string | Nombre de la empresa de la persona que accederá al centro.

##### Posibles respuestas

* Visita registrada correctamente

Formato: `JSON`

HTTP code: `200`
````json
{
    "message:ok": "Has registrado la entrada del empleado",
    "location": "/app/external-visit",
    "extra_data": {
        "message": "Has registrado la entrada del empleado"
    }
}
````

* Checkout de la visita externa (la persona ya se encontraba dentro del centro)

Formato: `JSON`

HTTP code: `200`
````json
{
    "location": "/app/external-visit?modal=/app/external-visit/<uid_external_visit>/checkout",
    "extra_data": {
        "externalVisit": <uid_external_visit>
    }
}
````

* Falta especificar el centro de trabajo

Formato: `JSON`

HTTP code: `200`
````json
{
    "location": "/app/external-visit?modal=/app/external-visit/create...",
    "extra_data": {
        "workplace": "Seleccione un centro de trabajo"
    },
    "reload": true
}
````

* Falta especificar el uid de la etiqueta de la actividad que desempeñará la persona que accederá al centro

Formato: `JSON`

HTTP code: `200`
````json
{
    "location": "/app/external-visit?modal=/app/external-visit/create...",
    "extra_data": {
        "workplace_label": "Seleccione la actividad del centro"
    },
    "reload": true
}
````

* Algún campo es incorrecto

Formato: `JSON`

HTTP code: `200`
````json
{
    "location": "/app/external-visit?modal=/app/external-visit/create...",
    "extra_data": {
        "error": {
            "vat": "El DNI que has introducido no es válido"
        }
    }
}
````

### Otros errores

* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json
{
    "error": "..."
}
````