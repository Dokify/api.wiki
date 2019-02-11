| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear grupo](#crear-grupo---post-appgroup) | POST | `/app/group`
| [Estado documentación](#estado-documentación---get-appgroupgroupstatus) | GET | `/app/group/:group/status`

-------------------


### Crear grupo - `POST /app/group`

Crear un grupo dentro de la organización de mi empresa.



##### URL

https://dokify.net/app/group

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
organization|string|Id del organizador donde se creará el grupo
name|string|Nombre del grupo a crear
description|string|Descripción del grupo creado

##### Ejemplo Petición

Queremos crear un grupo con nombre 'Centro de Algeciras' en el organizador uid:'3248'.

POST
https://dokify.net/app/group/

Parámetros form-data
organization: 3248
name: Centro de Algeciras
description: Descripción

##### Ejemplo Respuesta

HTTP code: `201`

```json
{
    "active": true,
    "can_access_folders": false,
    "category": false,
    "company": {
        "activity": "",
        "address": "C/ FRAILE 20",
        "agreement": "Ingenieria y oficinas de estudios técnicos",
        "alerts": 0,
        "can_access_aki_ldap": false,
        "can_access_leroy_ldap": false,
        "can_suggest": false,
        "checkbox": true,
        "commercial": "CONSTRUCCIONES ARCHY",
        "completed": 57.74647887323944,
        "connection": [],
        "contact": {
            "uid": "432955",
            "name": "Lioba Contacto",
            "fullname": "Lioba Contacto Donoso Carbajo",
            "email": "lioba.donoso@dokify.net",
            "phone": "48594654",
            "mobile": "",
            "language": "en",
            "locale": "en_GB.utf8"
        },
        "contracts": {
            "companies": {
                "src": "/app/company/5/counter?type=company"
            },
            "employees": {
                "src": "/app/company/5/counter?type=employee&network=true&contracts=true"
            },
            "machines": {
                "src": "/app/company/5/counter?type=machine&network=true&contracts=true"
            }
        },
        "corporation": {
            "uid": null
        },
        "country": {
            "uid": 174,
            "name": "España"
        },
        "cp": "28020",
        "env": {
            "companies": {
                "src": "/app/company/5/counter?type=company",
                "total": 29
            },
            "employees": {
                "src": "/app/company/5/counter?type=employee",
                "total": 54
            },
            "machines": {
                "src": "/app/company/5/counter?type=machine",
                "total": 12
            },
            "docs": {
                "pending": 43,
                "attached": 16,
                "validated": 93,
                "expired": 8,
                "rejected": 0
            },
            "progress": 58.125,
            "ok": false
        },
        "exports": [],
        "files_quota": {
            "used": 2701152,
            "total": 0
        },
        "has_own_requirements": true,
        "has_partner": true,
        "has_transfer_pending": false,
        "in_trash": false,
        "instanceof": "empresa",
        "invoices_count": 3,
        "is_client": false,
        "is_contract": false,
        "is_corporation": false,
        "is_direct_client": false,
        "is_login": true,
        "is_manager": true,
        "is_own": true,
        "is_referrer": false,
        "is_self_controlled": true,
        "is_validation_partner": false,
        "kind": {
            "0": "company",
            "1": "requestable",
            "kind": 0,
            "is_company": true,
            "is_self_employed": false,
            "is_temp_agency": false
        },
        "labels": [],
        "legal_rep": "",
        "license": {
            "duration": 0,
            "expiration": 0,
            "is_enterprise": true,
            "is_free": false,
            "is_premium": false,
            "is_temporary": false,
            "is_renovable": false,
            "is_expired": false,
            "item_count": 0,
            "name": "enterprise",
            "timestamp": 0,
            "type": 2,
            "client_pay": false
        },
        "locale": "es_ES.utf8",
        "logo": "https://d1is4mys2klnrz.cloudfront.net/2750a068654d44aabfff9751f8846493-1482243552.jpg",
        "manager": {
            "uid": null
        },
        "min_app_version": 2,
        "module": 1,
        "name": "Dokify Demo",
        "network": {
            "companies": {
                "total": 33,
                "src": "/app/company/5/counter?network=true&type=company"
            },
            "employees": {
                "total": null,
                "src": "/app/company/5/counter?network=true&type=employee&own=false"
            },
            "machines": {
                "total": null,
                "src": "/app/company/5/counter?network=true&type=machine&own=false"
            }
        },
        "num_works": 14,
        "num_clients": 7,
        "ok": false,
        "only_network": {
            "companies": {
                "total": 33,
                "src": "/app/company/5/counter?network=true&type=company"
            },
            "employees": {
                "total": null,
                "src": "/app/company/5/counter?network=true&type=employee&own=false&excludeOwn=true"
            },
            "machines": {
                "total": null,
                "src": "/app/company/5/counter?network=true&type=machine&own=false&excludeOwn=true"
            }
        },
        "prevention_service": "B64076482",
        "progress": {
            "pending": {
                "name": "pending",
                "percent": 30.985915492957748,
                "count": "22",
                "total": 71
            },
            "attached": {
                "name": "attached",
                "percent": 1.408450704225352,
                "count": "1",
                "total": 71
            },
            "validated": {
                "name": "validated",
                "percent": 57.74647887323944,
                "count": "41",
                "total": 71
            },
            "expired": {
                "name": "expired",
                "percent": 9.859154929577464,
                "count": "7",
                "total": 71
            },
            "rejected": {
                "name": "rejected",
                "percent": 0,
                "count": 0,
                "total": 71
            }
        },
        "read_only": false,
        "referrer": null,
        "referrer_commissions": null,
        "requests": {
            "labels": []
        },
        "shortname": "Dokify Demo",
        "state": {
            "uid": 28,
            "name": "Madrid"
        },
        "town": [],
        "type": "company",
        "uid": 5,
        "upload_limit": 52428800,
        "uuid": "company-5",
        "validation_config": [],
        "vat": "50546166D",
        "visible": true,
        "header_image": "",
        "has_custom_login": false,
        "client_to_pay": null,
        "mutual_insurer": 1,
        "mutual_insurer_info": {
            "uid": "1",
            "name": "Asepeyo nº15",
            "phone": "900151000"
        },
        "license_for_contracts": "0.000",
        "has_generated_invoice_not_paid": false,
        "docs": {
            "pending": "22",
            "attached": "1",
            "validated": "41",
            "expired": "7",
            "rejected": 0
        },
        "num_requirements": 0,
        "route": {
            "name": "company",
            "params": {
                "company": 5
            }
        }
    },
    "coordinator": null,
    "has_client_relation": null,
    "related_client": null,
    "description": "Descripción",
    "instanceof": "agrupador",
    "is_own": true,
    "kind": null,
    "login_is_coordinator": false,
    "module": null,
    "name": "Centro de Algeciras",
    "num_companies": null,
    "num_employees": null,
    "num_machines": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": "agrupamiento",
        "name": "Centros",
        "route": {
            "name": "organization",
            "params": {
                "organization": 3248
            }
        },
        "type": "organization",
        "uid": 3248,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": false
    },
    "route": null,
    "type": "group",
    "uid": 79794,
    "uuid": null,
    "can_edit_address": false,
    "can_edit_duration": false,
    "start_date": null,
    "end_date": null,
    "about_expire_email_date": null,
    "expired_email_date": null,
    "completed_percentage": 0,
    "address": ""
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