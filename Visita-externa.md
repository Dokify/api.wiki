Cada registro de acceso en un centro de trabajo de una persona que no forma parte de la red de CAE de la empresa lo guardamos como una visita externa.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear visita externa](#crear-visita-externa---post-appexternal-visit) | POST | `/app/external-visit`

-----------

### Crear visita externa - `POST /app/external-visit`

Realizar una visita externa para una persona no registrada en dokify para un centro de trabajo concreto. La visita externa se registrará asociada al usuario que está vinculado a la API.

##### URL

https://app.dokify.net/app/external-visit

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
name  | string | Nombre de la persona que accederá al centro.
surname  | string | Apellido de la persona que accederá al centro.
vat  | string | NIF de la persona que accederá al centro.
country  | string | Código de país ISO 3166 (Alpha-2) (https://www.iso.org/obp/ui/#search/code/)
workplace_label  | int | (Opcional) Uid de la etiqueta que corresponda para la actividad que desempeñará la persona que accederá al centro.
email  | string | Email de la persona que accederá al centro.
description  | string | (Opcional) Motivo de la visita.
send_email  | int | (0 o 1) Indica si se quiere enviar un email a la persona que accederá al centro con el QR de acceso a los centros.
visit_to  | string | (Opcional) Nombre de la persona a la que se visitará en el centro.
vehicle_plate  | string | (Opcional) Matrícula del vehículo de la persona que accederá al centro.
company_name  | string | (Opcional) Nombre de la empresa de la persona que accederá al centro.
authorized_period_start  | string | (Opcional) Inicio del periodo autorizado, formato d/m/Y.
authorized_period_end  | string | (Opcional) Fin del periodo autorizado, formato d/m/Y.
##### Posibles respuestas

* Visita registrada correctamente

Formato: `JSON`

HTTP code: `201`
````json
{
    "uid": 325069,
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
        "current_workplace": null,
        "docs": null,
        "email": null,
        "firstname": "Pepe",
        "gender": null,
        "has_pending_assignments": null,
        "in_trash": null,
        "instanceof": null,
        "is_login": null,
        "is_own": null,
        "is_preventive_resource": null,
        "kind": null,
        "location": null,
        "logo": false,
        "logo_url": null,
        "manager": null,
        "mobile": null,
        "module": null,
        "name": "Pepe Pérez Gómez",
        "nif": null,
        "ok": null,
        "phone": null,
        "postal": null,
        "professional_category": null,
        "progress": null,
        "requests": null,
        "route": {
            "name": "employee",
            "params": {
                "employee": 686947
            }
        },
        "secretaryemail": null,
        "signup_at": null,
        "ss_number": null,
        "state": null,
        "suitable": null,
        "surname": "Pérez Gómez",
        "town": null,
        "transferable": null,
        "trash_companies": null,
        "type": "employee",
        "uid": 686947,
        "unit": null,
        "uuid": "employee-686947",
        "vat": "52247053T",
        "num_clients": null,
        "timezone": null,
        "tz_offset": null,
        "locale": null,
        "ua": null
    },
    "company": {
        "uid": 5
    },
    "checkin_date": 1711115676,
    "checkin_profile": {
        "uid": 92388
    },
    "workplace": {
        "uid": 313167
    },
    "label": {
        "uid": null
    },
    "checkout_date": null,
    "checkout_profile": {
        "uid": null
    },
    "duration": null,
    "latlng": "40.4053713,-3.5594026",
    "status": 6,
    "description": "",
    "user_address": "",
    "user_timezone": {
        "timezone_type": 3,
        "timezone": "Europe/Madrid"
    },
    "format": "externalvisit",
    "type": "externalvisit",
    "state_rgpd": null
    "state_workplace_risk": null
    "state_upload_documents": null
}
````

* La persona ya se encontraba dentro del centro

Formato: `JSON`

HTTP code: `200`
````json
{
    "uid": 325069,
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
        "current_workplace": null,
        "docs": null,
        "email": null,
        "firstname": "Pepe",
        "gender": null,
        "has_pending_assignments": null,
        "in_trash": null,
        "instanceof": null,
        "is_login": null,
        "is_own": null,
        "is_preventive_resource": null,
        "kind": null,
        "location": null,
        "logo": false,
        "logo_url": null,
        "manager": null,
        "mobile": null,
        "module": null,
        "name": "Pepe Pérez Gómez",
        "nif": null,
        "ok": null,
        "phone": null,
        "postal": null,
        "professional_category": null,
        "progress": null,
        "requests": null,
        "route": {
            "name": "employee",
            "params": {
                "employee": 686947
            }
        },
        "secretaryemail": null,
        "signup_at": null,
        "ss_number": null,
        "state": null,
        "suitable": null,
        "surname": "Pérez Gómez",
        "town": null,
        "transferable": null,
        "trash_companies": null,
        "type": "employee",
        "uid": 686947,
        "unit": null,
        "uuid": "employee-686947",
        "vat": "52247053T",
        "num_clients": null,
        "timezone": null,
        "tz_offset": null,
        "locale": null,
        "ua": null
    },
    "company": {
        "uid": 5
    },
    "checkin_date": 1711115676,
    "checkin_profile": {
        "uid": 92388
    },
    "workplace": {
        "uid": 313167
    },
    "label": {
        "uid": null
    },
    "checkout_date": null,
    "checkout_profile": {
        "uid": null
    },
    "duration": null,
    "latlng": "40.4053713,-3.5594026",
    "status": 6,
    "description": "",
    "user_address": "",
    "user_timezone": {
        "timezone_type": 3,
        "timezone": "Europe/Madrid"
    },
    "format": "externalvisit",
    "type": "externalvisit",
    "state_rgpd": null
    "state_workplace_risk": null
    "state_upload_documents": null
}
````

* Falta especificar el centro de trabajo

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "El usuario no tiene ningún centro de trabajo asociado.",
    "field_errors": [
        {
            "key": "workplace",
            "value": "El usuario no tiene ningún centro de trabajo asociado."
        }
    ]
}
````

* Falta especificar el uid de la etiqueta de la actividad que desempeñará la persona que accederá al centro

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "Es obligatorio especificar la actividad a desempeñar en este centro de trabajo",
    "field_errors": [
        {
            "key": "workplace_label",
            "value": "Es obligatorio especificar la actividad a desempeñar en este centro de trabajo."
        }
    ]
}
````

* Algún campo es incorrecto

Formato: `JSON`

HTTP code: `400`
````json
{
    "status": 400,
    "global_error": "El DNI que has introducido no es válido",
    "field_errors": [
        {
            "key": "vat",
            "value": "1234"
        }
    ]
}
````


* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json
{
    "error": "..."
}
````