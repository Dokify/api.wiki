| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear invitación empresa](#-crear-invitación-empresa---post-appcompanyinvitationsend) | POST | `/app/company/invitation/send`
 [Listar grupos](#listar-grupos---post-appcompanygroupslist) | GET | `/app/company/groups/list`
| [Asignar Grupos](#asignar-grupos---post-appcompanyvatassigngroupsgroupgroupid1groupgroupid2) | POST | `/app/company/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`
| [Estado de la Contrata](#-estado-de-la-contrata---get-appcompanyvatstatus) | GET | `/app/company/:vat/status`
| [Anular todos los documentos](#anular-todos-los-documentos---post-appcompanyvatreqtyperejectall) | POST | `/app/company/:vat/reqtype/reject/all`
| [Listar asignaciones](#asignacion-empresa) | GET | `/app/company/:vat/asignments`
| [Información](#datos-asociados) | GET | `/app/company/:vat/info`
| [Documentos](#documentos) | GET | `/app/company/:vat/docs`

-------------------

<h3 id="crearinvitacion"> Crear invitación empresa - `POST /app/company/invitation/send`</h3>

Crear una invitación para que una empresa trabaje como mi contrata en dokify.

##### URL

https://dokify.net/app/company/invitation/send

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|CIF de la empresa que queremos invitar
email|string|Email de la empresa donde se enviará la invitación
name|string|Nombre de la empresa
country|string|Identificador del país de la empresa. Code number de la ISO 3166, por ejemplo España es 724. http://kirste.userpage.fu-berlin.de/diverse/doc/ISO_3166.html
phone|string|[opcional] Teléfono de la empresa invitada



#### Ejemplo Petición

Queremos invitar a un empresa con los siguientes datos:

- vat: 123457890123
- email: prob2an345do12@correo.es
- name: Empresa prueba
- country: 008
- phone: 916166666


POST
https://dokify.net/app/company/invitation/send

##### Ejemplo Respuesta

HTTP code: `201`

```json
{
    "cif": "123457890123",
    "clients": {},
    "conf_assigns": "/app/company/invitation/36826/assigns",
    "conf_clients": "/app/company/invitation/36826/clients",
    "date": 1549981329,
    "deadline_date": 1551705729,
    "editable": true,
    "email": "prob2an345do12@correo.es",
    "for": {
        "name": "email",
        "value": "prob2an345do12@corre",
        "title": "prob2an345do12@correo.es"
    },
    "instanceof": "signinRequest",
    "is_external": true,
    "is_login": true,
    "kind": [
        "invitation"
    ],
    "locale": "en_GB.utf8",
    "module": 92,
    "name": "Empresa prueba",
    "ok": false,
    "pending": true,
    "phone": "916166666",
    "route": {
        "name": "company-invitation",
        "params": {
            "invitation": 36826
        }
    },
    "status": {
        "assigns": true,
        "clients": true,
        "icon": "pending",
        "text": "configurar clientes"
    },
    "token": "5c62c88196b9b",
    "type": "invitation",
    "uid": 36826,
    "user": {
        "email": "delmoral_mj@hotmail.com",
        "name": "PruebaAPI T2app @PruebaAPI",
        "firstname": "PruebaAPI",
        "locale": "es_ES.utf8",
        "short": "PruebaAPI T2app @Pru",
        "username": "PruebaAPI"
    },
    "accepted_date": null,
    "country": null,
    "expired_email_date": null,
    "invited_company": null,
    "group_assigns": null
}
````

Datos más relevantes en la respuesta:

**pending** (boolean): Si la invitación está 'pending' quiere decir que no se ha enviado y falta configuración que es necesario hacer desde dokify. Esto solo sucede cuando la empresa cliente (en este caso vosotros) tiene que hacer ciertas acciones para poder invitar. En vuestro caso no es necesaria configuración de momento, en cualquier caso, si hubiera algún problema, es algo que podéis hablar con mis compañeros de implantación.

**is_external** (boolean): Indica si la empresa no está registrada en dokify y tiene que completar el registro introduciendo sus datos. Si no es external, quiere decir que la empresa ya estaba registrada en dokify y simplemente tiene que aceptar una notificación interna para crear la relación con vuestra empresa. Si es una invitación externa también enviamos un email donde peuden aceptar la solicitud directamente.


**deadline_date** (timestamp): Fecha en formato timestamp que indica el tiempo límite de la empresa invitada para contestar, este dato se le comunica a la empresa en el email para que lo tenga en cuenta.

-------------------



### Listar Grupos - `POST /app/company/groups/list`

Devuelve un listado en formato JSON de los grupos de la empresa, cada grupo incluye los datos más relevantes

Datos por cada grupo:
```json
{
    "active": true,
    "can_access_folders": null,
    "category": false,
    "company": null,
    "coordinator": null,
    "has_client_relation": null,
    "related_client": null,
    "description": "",
    "instanceof": null,
    "is_own": null,
    "kind": null,
    "login_is_coordinator": null,
    "module": null,
    "name": "ENVIO A DOMICILIO",
    "num_companies": null,
    "num_employees": null,
    "num_machines": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": "agrupamiento",
        "name": "PUESTOS DE TRABAJO",
        "route": {
            "name": "organization",
            "params": {
                "organization": 961
            }
        },
        "type": "organization",
        "uid": 961,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": false
    },
    "route": null,
    "type": "group",
    "uid": 42871,
    "uuid": null,
    "can_edit_address": false,
    "can_edit_duration": false,
    "start_date": null,
    "end_date": null,
    "about_expire_email_date": null,
    "expired_email_date": null,
    "completed_percentage": 0,
    "address": "",
    "requests_attached": "1",
    "requests_rejected": "2",
    "requests_expired": "29",
    "requests_validated": "635",
    "requests_pending": "29",
    "docs_status_updated_at": {
        "date": "2018-10-16 12:19:31.000000",
        "timezone_type": 3,
        "timezone": "UTC"
    }
}
```

##### URL

https://dokify.net/app/company/groups/list

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
organization|int|[opcional] Id del organizador por el que queremos filtrar

##### Ejemplo Petición

GET https://dokify.net/app/company/groups/list?organization=961

##### Ejemplo Respuesta

HTTP code: `200`

```json
[{
    "active": true,
    "can_access_folders": null,
    "category": false,
    "company": null,
    "coordinator": null,
    "has_client_relation": null,
    "related_client": null,
    "description": "",
    "instanceof": null,
    "is_own": null,
    "kind": null,
    "login_is_coordinator": null,
    "module": null,
    "name": "ENVIO A DOMICILIO",
    "num_companies": null,
    "num_employees": null,
    "num_machines": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": "agrupamiento",
        "name": "PUESTOS DE TRABAJO",
        "route": {
            "name": "organization",
            "params": {
                "organization": 961
            }
        },
        "type": "organization",
        "uid": 961,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": false
    },
    "route": null,
    "type": "group",
    "uid": 42871,
    "uuid": null,
    "can_edit_address": false,
    "can_edit_duration": false,
    "start_date": null,
    "end_date": null,
    "about_expire_email_date": null,
    "expired_email_date": null,
    "completed_percentage": 0,
    "address": "",
    "requests_attached": "1",
    "requests_rejected": "2",
    "requests_expired": "29",
    "requests_validated": "635",
    "requests_pending": "29",
    "docs_status_updated_at": {
        "date": "2018-10-16 12:19:31.000000",
        "timezone_type": 3,
        "timezone": "UTC"
    }
}, {
    "active": true,
    "can_access_folders": null,
    "category": false,
    "company": null,
    "coordinator": null,
    "has_client_relation": null,
    "related_client": null,
    "description": null,
    "instanceof": null,
    "is_own": null,
    "kind": null,
    "login_is_coordinator": null,
    "module": null,
    "name": "FONTANERO\/A",
    "num_companies": null,
    "num_employees": null,
    "num_machines": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": "agrupamiento",
        "name": "PUESTOS DE TRABAJO",
        "route": {
            "name": "organization",
            "params": {
                "organization": 961
            }
        },
        "type": "organization",
        "uid": 961,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": false
    },
    "route": null,
    "type": "group",
    "uid": 42881,
    "uuid": null,
    "can_edit_address": false,
    "can_edit_duration": false,
    "start_date": null,
    "end_date": null,
    "about_expire_email_date": null,
    "expired_email_date": null,
    "completed_percentage": 0,
    "address": "",
    "requests_attached": "0",
    "requests_rejected": "11",
    "requests_expired": "114",
    "requests_validated": "1533",
    "requests_pending": "28",
    "docs_status_updated_at": {
        "date": "2018-10-16 21:08:57.000000",
        "timezone_type": 3,
        "timezone": "UTC"
    }
}]
```

-------------------



### Asignar Grupos - `POST /app/company/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`

Devuelve un listado en formato JSON de las asignaciones realizadas que incluye los datos más relevantes de cada asignación.

Datos por cada asignación:
```json
{
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
        "active": true,
        "can_access_folders": null,
        "category": "clients",
        "company": null,
        "coordinator": null,
        "has_client_relation": null,
        "related_client": null,
        "description": "Prueba",
        "instanceof": null,
        "is_own": null,
        "kind": null,
        "login_is_coordinator": null,
        "module": null,
        "name": "Cliente Prueba Gregorio",
        "num_companies": null,
        "num_employees": null,
        "num_machines": null,
        "organization": null,
        "route": null,
        "type": "group",
        "uid": 68022,
        "uuid": null,
        "can_edit_address": false,
        "can_edit_duration": false,
        "start_date": null,
        "end_date": null,
        "about_expire_email_date": null,
        "expired_email_date": null,
        "completed_percentage": 0,
        "address": "",
        "requests_attached": "0",
        "requests_rejected": "0",
        "requests_expired": "1",
        "requests_validated": "17",
        "requests_pending": "13",
        "docs_status_updated_at": {
            "date": "2019-02-05 05:02:13.000000",
            "timezone_type": 3,
            "timezone": "UTC"
        },
        "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": null,
        "name": "Clientes",
        "route": null,
        "type": null,
        "uid": 1181,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 699893359,
    "has_all_documents_valid": -1
}
```

##### URL

https://dokify.net/app/company/:vat/assign/groups?group[]=:groupId1

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
cif|string|CIF de la empresa a la que queremos asginar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos asignar el grupo con id `68022` a la empresa con cif `N3870474H`

POST
https://dokify.net/app/company/N3870474H/assign/groups?group[]=68022

##### Ejemplo Respuesta

HTTP code: `200`

```json
[{
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
        "active": true,
        "can_access_folders": null,
        "category": "clients",
        "company": null,
        "coordinator": null,
        "has_client_relation": null,
        "related_client": null,
        "description": "Prueba",
        "instanceof": null,
        "is_own": null,
        "kind": null,
        "login_is_coordinator": null,
        "module": null,
        "name": "Cliente Prueba Gregorio",
        "num_companies": null,
        "num_employees": null,
        "num_machines": null,
        "organization": null,
        "route": null,
        "type": "group",
        "uid": 68022,
        "uuid": null,
        "can_edit_address": false,
        "can_edit_duration": false,
        "start_date": null,
        "end_date": null,
        "about_expire_email_date": null,
        "expired_email_date": null,
        "completed_percentage": 0,
        "address": "",
        "requests_attached": "0",
        "requests_rejected": "0",
        "requests_expired": "1",
        "requests_validated": "17",
        "requests_pending": "13",
        "docs_status_updated_at": {
            "date": "2019-02-05 05:02:13.000000",
            "timezone_type": 3,
            "timezone": "UTC"
        },
        "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
        "category": null,
        "company": null,
        "instanceof": null,
        "name": "Clientes",
        "route": null,
        "type": null,
        "uid": 1181,
        "hierarchy": null,
        "mandatory": null,
        "readonly": null,
        "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 699893359,
    "has_all_documents_valid": -1
}]
````

<h3 id="estadocontrata"> Estado de la contrata - `GET /app/company/:vat/status`</h3>

Devuelve un listado en formato JSON con el estado de la contrata

Datos por cada asignación:
```json
{"status":true}
```

##### URL

https://dokify.net/app/company/Q4651694D/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|CIF de la empresa que queremos consultar su estado

##### Ejemplo Petición

Queremos consultar el estado de la contrata con cif `Q4651694D`

POST
https://dokify.net/app/company/Q4651694D/status

##### Ejemplo Respuesta

HTTP code: `200`

```json
{"status":false}
````

-------------------


### Anular todos los documentos - `POST /app/company/:vat/reqtype/reject/all/`

Devuelve un listado en formato JSON de los documentos anulados que incluye los datos más relevantes de cada request.

Datos por cada documento anulado:
```json
{
    "uid": 8,
    "name": "Compromiso de Cumplimiento de PRL",
    "is_public": null,
    "requests": [
...
        "requesters": ["Empresa", "Dokify Demo"],
        "status_code": 4,
        "ok": false,
        "open": false,
        "origin": {
            "activity": null,
            "address": "C\/ FRAILE 20",
            "agreement": "Ingenieria y oficinas de estudios t\u00e9cnicos",
            "alerts": null,
            "can_access_aki_ldap": null,
            "can_access_leroy_ldap": null,
            "can_suggest": null,
            "checkbox": null,
            "commercial": "CONSTRUCCIONES ARCHY",
            "completed": null,
            "connection": null,
            "contact": null,
            "contracts": null,
            "corporation": {
                "uid": null
            },
            "country": null,
            "cp": "28020",
            "env": null,
            "exports": null,
            "files_quota": null,
            "has_own_requirements": null,
            "has_partner": null,
            "has_transfer_pending": null,
            "in_trash": null,
            "instanceof": "empresa",
            "invoices_count": null,
            "is_client": null,
            "is_contract": null,
            "is_corporation": false,
            "is_direct_client": null,
            "is_login": null,
            "is_manager": true,
            "is_own": null,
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
            "labels": null,
            "legal_rep": "",
            "license": null,
            "locale": null,
            "logo": "https:\/\/d1is4mys2klnrz.cloudfront.net\/2750a068654d44aabfff9751f8846493-1482243552.jpg",
            "manager": null,
            "min_app_version": null,
            "module": null,
            "name": "Dokify Demo",
            "network": null,
            "num_works": null,
            "num_clients": null,
            "ok": null,
            "only_network": null,
            "prevention_service": "B64076482",
            "progress": null,
            "read_only": null,
            "referrer": null,
            "referrer_commissions": null,
            "requests": null,
            "shortname": "Dokify Demo",
            "state": {
                "uid": 28,
                "name": "Madrid"
            },
            "town": [],
            "type": "company",
            "uid": 5,
            "upload_limit": null,
            "uuid": "company-5",
            "validation_config": null,
            "vat": "50546166D",
            "visible": null,
            "header_image": "",
            "has_custom_login": false,
            "client_to_pay": null,
            "mutual_insurer": 1,
            "mutual_insurer_info": null,
            "license_for_contracts": "0.000",
            "has_generated_invoice_not_paid": null,
            "route": {
                "name": "company",
                "params": {
                    "company": 5
                }
            },
            "context": "Empresa"
        }
...
    }
```

##### URL

https://dokify.net/app/company/Q3464627C/reqtype/reject/all?comment=Comentario%20de%20Ejemplo

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|CIF de la empresa que queremos anular su documentación
comment|string|[opcional] Comentario mostrado en la aplicación para tener un control sobre la acción realizada.

##### Ejemplo Petición

Queremos anular toda la documentación de la empresa con id `93443`.

POST
https://dokify.net/app/company/Q3464627C/reqtype/reject/all

##### Ejemplo Respuesta

HTTP code: `200`

```json
[{
    "uid": 8,
    "name": "Compromiso de Cumplimiento de PRL",
    "is_public": null,
    "requests": [{
        "allowed_formats": [],
        "checked": true,
        "certification": true,
        "company_ref": false,
        "company_ref_names": [],
        "date_updated": false,
        "disabled": false,
        "element": {
            "activity": "",
            "address": "C\/Margarita Salas N\u00ba12",
            "agreement": "",
            "alerts": 0,
            "can_access_aki_ldap": false,
            "can_access_leroy_ldap": false,
            "can_suggest": false,
            "checkbox": true,
            "commercial": "Papelerias G\u00f3mez",
            "completed": 60,
            "connection": [1],
            "contact": {
                "uid": "435126",
                "name": "Papeleria",
                "fullname": "Papeleria G\u00f3mez",
                "email": "lioba.donoso2@dokify.net",
                "phone": "459932544",
                "mobile": "",
                "language": "es",
                "locale": "es_ES.utf8"
            },
            "contracts": {
                "companies": {
                    "src": "\/app\/company\/93443\/counter?type=company"
                },
                "employees": {
                    "src": "\/app\/company\/93443\/counter?type=employee\u0026network=true\u0026contracts=true"
                },
                "machines": {
                    "src": "\/app\/company\/93443\/counter?type=machine\u0026network=true\u0026contracts=true"
                }
            },
            "corporation": {
                "uid": null
            },
            "country": {
                "uid": 174,
                "name": "Espa\u00f1a"
            },
            "cp": "28919",
            "env": {
                "companies": {
                    "src": "\/app\/company\/93443\/counter?type=company",
                    "total": 1
                },
                "employees": {
                    "src": "\/app\/company\/93443\/counter?type=employee",
                    "total": 3
                },
                "machines": {
                    "src": "\/app\/company\/93443\/counter?type=machine",
                    "total": 1
                },
                "docs": {
                    "pending": 9,
                    "attached": 0,
                    "validated": 16,
                    "expired": 0,
                    "rejected": 2
                },
                "progress": 59.25925925925926,
                "ok": false
            },
            "exports": [],
            "files_quota": {
                "used": 0,
                "total": 52428800
            },
            "has_own_requirements": false,
            "has_partner": false,
            "has_transfer_pending": false,
            "in_trash": false,
            "instanceof": "empresa",
            "invoices_count": 0,
            "is_client": false,
            "is_contract": true,
            "is_corporation": false,
            "is_direct_client": false,
            "is_login": false,
            "is_manager": false,
            "is_own": false,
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
                "is_enterprise": false,
                "is_free": true,
                "is_premium": false,
                "is_temporary": false,
                "is_renovable": false,
                "is_expired": false,
                "item_count": 0,
                "name": "free",
                "timestamp": 0,
                "type": 0,
                "client_pay": false
            },
            "locale": "es_ES.utf8",
            "logo": false,
            "manager": {
                "uid": null
            },
            "min_app_version": 2,
            "module": 1,
            "name": "Papelerias G\u00f3mez",
            "network": {
                "companies": {
                    "total": null,
                    "src": "\/app\/company\/93443\/counter?network=true\u0026type=company"
                },
                "employees": {
                    "total": null,
                    "src": "\/app\/company\/93443\/counter?network=true\u0026type=employee\u0026own=false"
                },
                "machines": {
                    "total": null,
                    "src": "\/app\/company\/93443\/counter?network=true\u0026type=machine\u0026own=false"
                }
            },
            "num_works": 1,
            "num_clients": 1,
            "ok": false,
            "only_network": {
                "companies": {
                    "total": null,
                    "src": "\/app\/company\/93443\/counter?network=true\u0026type=company"
                },
                "employees": {
                    "total": null,
                    "src": "\/app\/company\/93443\/counter?network=true\u0026type=employee\u0026own=false\u0026excludeOwn=true"
                },
                "machines": {
                    "total": null,
                    "src": "\/app\/company\/93443\/counter?network=true\u0026type=machine\u0026own=false\u0026excludeOwn=true"
                }
            },
            "prevention_service": "B64076482",
            "progress": {
                "pending": {
                    "name": "pending",
                    "percent": 0,
                    "count": 0,
                    "total": 5
                },
                "attached": {
                    "name": "attached",
                    "percent": 0,
                    "count": 0,
                    "total": 5
                },
                "validated": {
                    "name": "validated",
                    "percent": 60,
                    "count": "3",
                    "total": 5
                },
                "expired": {
                    "name": "expired",
                    "percent": 0,
                    "count": 0,
                    "total": 5
                },
                "rejected": {
                    "name": "rejected",
                    "percent": 40,
                    "count": "2",
                    "total": 5
                }
            },
            "read_only": false,
            "referrer": null,
            "referrer_commissions": null,
            "requests": {
                "labels": []
            },
            "shortname": "Papelerias G\u00f3mez",
            "state": {
                "uid": 46,
                "name": "Valencia"
            },
            "town": {
                "uid": 6973,
                "name": "Agullent"
            },
            "type": "company",
            "uid": 93443,
            "upload_limit": 3145728,
            "uuid": "company-93443",
            "validation_config": [],
            "vat": "U71346753",
            "visible": true,
            "header_image": "",
            "has_custom_login": false,
            "client_to_pay": null,
            "mutual_insurer": 4,
            "mutual_insurer_info": {
                "uid": "4",
                "name": "Fremap n\u00ba061",
                "phone": "900610061"
            },
            "license_for_contracts": "0.000",
            "has_generated_invoice_not_paid": false,
            "docs": {
                "pending": 0,
                "attached": 0,
                "validated": "3",
                "expired": 0,
                "rejected": "2"
            },
            "num_requirements": 0,
            "route": {
                "name": "company",
                "params": {
                    "company": 93443
                }
            }
        },
        "group_ref": null,
        "instanceof": "solicituddocumento",
        "name": "Compromiso de Cumplimiento de PRL (firma) \u0026laquo; Dokify Demo \u0026laquo; Empresa",
        "nick": "Compromiso de Cumplimiento de PRL (firma)",
        "requirement": {
            "active": true,
            "allowed_formats": [],
            "company": {
                "has_partner": true,
                "is_own": true,
                "logo": "https:\/\/d1is4mys2klnrz.cloudfront.net\/2750a068654d44aabfff9751f8846493-1482243552.jpg",
                "name": "Dokify Demo",
                "type": "company",
                "uid": "5"
            },
            "downloadable": false,
            "attach_multiple": true,
            "block_reattach": false,
            "duration": "0",
            "grace_period": 0,
            "example": {
                "active": true,
                "allowed_formats": [],
                "company": {
                    "has_partner": true,
                    "is_own": true,
                    "logo": "https:\/\/d1is4mys2klnrz.cloudfront.net\/2750a068654d44aabfff9751f8846493-1482243552.jpg",
                    "name": "Dokify Demo",
                    "type": "company",
                    "uid": "5"
                },
                "downloadable": false,
                "attach_multiple": true,
                "block_reattach": false,
                "duration": "0",
                "grace_period": 0,
                "example": null,
                "expiration_conf": "0",
                "handler_companies": [{
                    "uid": "5"
                }],
                "in_trash": false,
                "instanceof": "documento_atributo",
                "is_certification": false,
                "is_downloadable": true,
                "is_own": true,
                "kinds": [],
                "level1": true,
                "level2": true,
                "level3": true,
                "level4": true,
                "mandatory": true,
                "manual_expiring": false,
                "multiple": false,
                "name": "Compromiso de Cumplimiento de PRL (documento ejemplo)",
                "origin": {
                    "uid": "5",
                    "type": "company",
                    "route": {
                        "name": "company",
                        "params": {
                            "company": "5"
                        }
                    },
                    "instanceof": "empresa",
                    "name": "Dokify Demo",
                    "logo": "https:\/\/d1is4mys2klnrz.cloudfront.net\/2750a068654d44aabfff9751f8846493-1482243552.jpg",
                    "context": "Empresa"
                },
                "parent": false,
                "reference": {
                    "type": "0",
                    "company": false,
                    "chain": false,
                    "contracts": false,
                    "none": true
                },
                "replicate": 0,
                "requirement_type": {
                    "uid": 8
                },
                "route": {
                    "name": "requirement",
                    "params": {
                        "requirement": "84306"
                    }
                },
                "target": "company",
                "type": "requirement",
                "uid": "84306",
                "upload_type": 0,
                "validation_criteria": "",
                "can_have_attachment": true
            },
            "expiration_conf": "0",
            "handler_companies": [{
                "uid": "5"
            }],
            "in_trash": false,
            "instanceof": "documento_atributo",
            "is_certification": true,
            "is_downloadable": false,
            "is_own": true,
            "kinds": [],
            "level1": true,
            "level2": true,
            "level3": true,
            "level4": true,
            "mandatory": true,
            "manual_expiring": false,
            "multiple": false,
            "name": "Compromiso de Cumplimiento de PRL (firma)",
            "origin": {
                "uid": "5",
                "type": "company",
                "route": {
                    "name": "company",
                    "params": {
                        "company": "5"
                    }
                },
                "instanceof": "empresa",
                "name": "Dokify Demo",
                "logo": "https:\/\/d1is4mys2klnrz.cloudfront.net\/2750a068654d44aabfff9751f8846493-1482243552.jpg",
                "context": "Empresa"
            },
            "parent": false,
            "reference": {
                "type": "0",
                "company": false,
                "chain": false,
                "contracts": false,
                "none": true
            },
            "replicate": 0,
            "requirement_type": {
                "uid": 8
            },
            "route": {
                "name": "requirement",
                "params": {
                    "requirement": "84307"
                }
            },
            "target": "company",
            "type": "requirement",
            "uid": "84307",
            "upload_type": 1,
            "validation_criteria": "",
            "can_have_attachment": true
        },
        "requesters": ["Empresa", "Dokify Demo"],
        "status_code": 4,
        "ok": false,
        "open": false,
        "origin": {
            "activity": null,
            "address": "C\/ FRAILE 20",
            "agreement": "Ingenieria y oficinas de estudios t\u00e9cnicos",
            "alerts": null,
            "can_access_aki_ldap": null,
            "can_access_leroy_ldap": null,
            "can_suggest": null,
            "checkbox": null,
            "commercial": "CONSTRUCCIONES ARCHY",
            "completed": null,
            "connection": null,
            "contact": null,
            "contracts": null,
            "corporation": {
                "uid": null
            },
            "country": null,
            "cp": "28020",
            "env": null,
            "exports": null,
            "files_quota": null,
            "has_own_requirements": null,
            "has_partner": null,
            "has_transfer_pending": null,
            "in_trash": null,
            "instanceof": "empresa",
            "invoices_count": null,
            "is_client": null,
            "is_contract": null,
            "is_corporation": false,
            "is_direct_client": null,
            "is_login": null,
            "is_manager": true,
            "is_own": null,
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
            "labels": null,
            "legal_rep": "",
            "license": null,
            "locale": null,
            "logo": "https:\/\/d1is4mys2klnrz.cloudfront.net\/2750a068654d44aabfff9751f8846493-1482243552.jpg",
            "manager": null,
            "min_app_version": null,
            "module": null,
            "name": "Dokify Demo",
            "network": null,
            "num_works": null,
            "num_clients": null,
            "ok": null,
            "only_network": null,
            "prevention_service": "B64076482",
            "progress": null,
            "read_only": null,
            "referrer": null,
            "referrer_commissions": null,
            "requests": null,
            "shortname": "Dokify Demo",
            "state": {
                "uid": 28,
                "name": "Madrid"
            },
            "town": [],
            "type": "company",
            "uid": 5,
            "upload_limit": null,
            "uuid": "company-5",
            "validation_config": null,
            "vat": "50546166D",
            "visible": null,
            "header_image": "",
            "has_custom_login": false,
            "client_to_pay": null,
            "mutual_insurer": 1,
            "mutual_insurer_info": null,
            "license_for_contracts": "0.000",
            "has_generated_invoice_not_paid": null,
            "route": {
                "name": "company",
                "params": {
                    "company": 5
                }
            },
            "context": "Empresa"
        },
        "origin_is_handler": true,
        "route": {
            "name": "request",
            "params": {
                "request": "1886104264"
            }
        },
        "short": "Dokify Demo \u0026laquo; Empresa",
        "trash": false,
        "type": "request",
        "uid": "1886104264",
        "uuid": "request-1886104264",
        "criteria": "",
        "class": "rejected",
        "status": "Anulado",
        "load": "obligatorio",
        "manual_conf_expiring": false,
        "duration": false,
        "grace_period": 0,
        "auto_organization": false,
        "extra_info": false,
        "attach_multiple": true,
        "attachment": {
            "can_preview": true,
            "can_urgent": false,
            "date": "02\/02\/2019",
            "date_updated": false,
            "delayed_status": false,
            "expire": false,
            "expire_timestamp": 0,
            "fileId": "5c589ced8a46c059742600",
            "full_valid": false,
            "has_validation": false,
            "hexcolor": "",
            "is_near_expire": false,
            "is_near_reject": false,
            "is_renovation": false,
            "is_urgent": false,
            "load": "04\/02\/2019",
            "name": "Compromiso de Cumplimiento de PRL (documento ejemplo).html",
            "request": {
                "uid": "1886104264",
                "name": "Compromiso de Cumplimiento de PRL (firma) \u0026laquo; Dokify Demo \u0026laquo; Empresa"
            },
            "requestable": {
                "type": "company"
            },
            "requestString": "Dokify Demo \u0026laquo; Empresa",
            "requirement": {
                "alias": "Compromiso de Cumplimiento de PRL (firma)",
                "allowed_formats": null,
                "attach_multiple": true,
                "block_reattach": false,
                "auto_organization": null,
                "duration": null,
                "grace_period": 0,
                "manual_conf_expiring": null,
                "manual_expiring": false,
                "origin": null,
                "handler_companies": null,
                "origin_is_handler": null,
                "owner": null,
                "route": null,
                "target": "1",
                "type": "requirement",
                "uid": 84307,
                "uuid": "requirement-84307"
            },
            "reviewed": false,
            "reviews": [],
            "status": 4,
            "type": "attachment",
            "uid": 2726260,
            "update": 1549968832,
            "uuid": "attachment-2726260",
            "uploaded_at": 1549311213
        },
        "can_preview": true,
        "can_urgent": false,
        "urgent": false,
        "fileid": "5c589ced8a46c059742600"
    }]
}]
````

-------------------

### Asignaciones de una empresa - `GET /company/:vat/assignments` <a id="asignacion-empresa" />

Devuelve, en formato JSON, las asignaciones que tiene la empresa.

##### URL

https://dokify.net/app/company/B80406960/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | CIF de la empresa

##### Ejemplo Petición

Se desea consultar el listado de las asignaciones que tiene una empresa con cif `B80406960`.

##### Ejemplo Respuesta

HTTP code: `200`

```
[
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": "workplaces",
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "IKEA SAN SEBASTIAN DE LOS REYES",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 73433,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "0",
      "requests_rejected": "23",
      "requests_expired": "0",
      "requests_validated": "1284",
      "requests_pending": "103",
      "docs_status_updated_at": {
        "date": "2019-05-09 15:19:41.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "CENTROS DE TRABAJO",
      "route": null,
      "type": null,
      "uid": 2723,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700163824,
    "has_all_documents_valid": 2
  },
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": false,
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "MANTENIMIENTO EN INSTALACIONES",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 72109,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "1",
      "requests_rejected": "105",
      "requests_expired": "893",
      "requests_validated": "9542",
      "requests_pending": "367",
      "docs_status_updated_at": {
        "date": "2019-02-06 18:55:56.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "PUESTOS DE TRABAJO",
      "route": null,
      "type": null,
      "uid": 2724,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700163864,
    "has_all_documents_valid": -1
  },
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": false,
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "SIN RIESGO ESPECIAL",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 72129,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "6",
      "requests_rejected": "842",
      "requests_expired": "3147",
      "requests_validated": "45804",
      "requests_pending": "3678",
      "docs_status_updated_at": {
        "date": "2019-02-06 18:56:14.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": true
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "RIESGOS",
      "route": null,
      "type": null,
      "uid": 2725,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700163869,
    "has_all_documents_valid": -1
  },
  {
    "description": null,
    "duration_days": null,
    "element": null,
    "group": {
      "active": true,
      "can_access_folders": null,
      "category": false,
      "company": null,
      "coordinator": null,
      "has_client_relation": null,
      "related_client": null,
      "description": "",
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "CAMIÓN CISTERNA",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 75348,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "0",
      "requests_rejected": "0",
      "requests_expired": "0",
      "requests_validated": "32",
      "requests_pending": "0",
      "docs_status_updated_at": {
        "date": "2019-05-03 10:20:15.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "TIPOS DE MAQUINARIA",
      "route": null,
      "type": null,
      "uid": 2728,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null
    },
    "starting_date": null,
    "type": null,
    "uid": 700299310,
    "has_all_documents_valid": -1
  }
]
```


-------------------

### Información de la empresa - `GET /company/:vat/info` <a id="datos-asociados" />

Devuelve, en formato JSON, la información de la empresa, incluídos los datos asociados a los anexos.

##### URL

https://dokify.net/app/company/B61200846/info

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | CIF de la empresa

##### Ejemplo Petición

Se desea consultar la información de la empreas con CIF `B61200846`.

##### Ejemplo Respuesta

HTTP code: `200`

```
{
   "address":"Badajoz 42 1\u00ba 3\u00aa",
   "agreement":"Quimicas",
   "can_pay_for_contracts":false,
   "commercial":"4ACTIONCHEM S.L.",
   "contract_homologation_enabled":false,
   "corporation":{
      "uid":null
   },
   "cp":"08005",
   "global_id":"e8d7a56b-9e0e-42cc-b576-55a17a0f7f44",
   "has_custom_login":false,
   "has_documents_sync_active":false,
   "header_image":"",
   "instanceof":"empresa",
   "is_corporation":false,
   "is_manager":false,
   "is_referrer":false,
   "is_self_controlled":true,
   "is_validation_authority":false,
   "is_validation_partner":false,
   "kind":{
      "0":"company",
      "1":"requestable",
      "kind":0,
      "is_company":true,
      "is_self_employed":false,
      "is_temp_agency":false
   },
   "legal_rep":"",
   "license_for_contracts":"0.000",
   "logo":false,
   "mutual_insurer":1,
   "name":"4ACTIONCHEM S.L.",
   "optimized_payment":false,
   "payment_for_application":false,
   "prevention_service":"-",
   "route":{
      "name":"company",
      "params":{
         "company":120626
      }
   },
   "shortname":"4ACTIONCHEM",
   "state":{
      "uid":8,
      "name":"Barcelona"
   },
   "town":{
      "uid":881,
      "name":"Barcelona"
   },
   "type":"company",
   "uid":120626,
   "uuid":"company-120626",
   "vat":"B61200846",
   "is_homologation_procurement":false,
   "has_homologation_private_network":false,
   "extra_data":[
      {
         "requirement":"SDS (Spanish) - 040124 PVA 098-05 (05\/99)",
         "client":"Torraspapel S.A.",
         "origin":"040124 PVA 098-05 (05\/99)",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"9002-89-5",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 040126 PVA 4\/98",
         "client":"Torraspapel S.A.",
         "origin":"040126 PVA 4\/98",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"9002-89-5",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      }
   ]
}

```

-------------------

### Documentación de la empresa - `GET /company/:vat/docs` <a id="documentos" />

Devuelve, en formato JSON, todos los tipos de documento que se solicitan a la empresa. Para cada tipo de documento se listan todas las solicitudes con su información (estado, fecha de caducidad, etc.)

##### URL

https://dokify.net/app/company/B61200846/docs

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | CIF de la empresa
mandatory | int | (opcional) Valor "1" si queremos sólo los documentos obligatorios
pending | int | (opcional) Valor "1" si queremos sólo los documentos que tenemos pendientes de anexar

##### Ejemplo Petición

Se desea consultar los documentos obligatorios que le faltan por anexar a la empresa con cif B80406960.
GET https://dokify.dev/app/company/B80406960/docs?mandatory=1&pending=1

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "9": {
        "uid": 9,
        "name": "Documento de asociación con la Mutua de Accidentes",
        "description": "Documento de acreditación de la relación establecida entre una persona física o jurídica (empresa) y una Mutua Colaboradora con la Seguridad Social, para la cobertura de los accidentes de trabajo y las enfermedades profesionales de todos y cada uno de sus trabajadores contratados por cuenta ajena.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 9
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529523": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Documento de asociación con la Mutua de Accidentes &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Documento de asociación con la Mutua de Accidentes",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": "0",
                    "grace_period": 0,
                    "example": null,
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        2,
                        3
                    ],
                    "labels": [],
                    "level1": false,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Documento de asociación con la Mutua de Accidentes",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 9
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117089"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "117089",
                    "upload_type": 0,
                    "validation_criteria": "Contrato de asociación a la mutua firmado por ambas partes o certificado firmado por la muta de accidentes.\r\n- La fecha debe coincidir con la de inicio de adhesión a la mutua.",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:35.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529523"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529523",
                "uuid": "request-1885529523",
                "criteria": "Contrato de asociación a la mutua firmado por ambas partes o certificado firmado por la muta de accidentes.\r\n- La fecha debe coincidir con la de inicio de adhesión a la mutua.",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": false,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "15": {
        "uid": 15,
        "name": "Planificación de la Actividad Preventiva",
        "description": "Documento que describe el plan de actividad preventiva con objeto de controlar los riesgos que resultan de la Evaluación de riesgos. Debe incluir los medios humanos y materiales necesarios, así como la asignación de los recursos económicos precisos para la consecución de los objetivos propuestos.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 15
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529519": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Planificación de la Actividad Preventiva &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Planificación de la Actividad Preventiva",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": "0",
                    "grace_period": 0,
                    "example": null,
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        2
                    ],
                    "labels": [],
                    "level1": false,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Planificación de la Actividad Preventiva",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 15
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117085"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "117085",
                    "upload_type": 0,
                    "validation_criteria": "<p><span data-sheets-value=\"{&quot;1&quot;:2,&quot;2&quot;:&quot;- Se debe especificar el nombre de empresa, fecha y firma del responsable de la empresa.\\n- Debe contener la Planificaci&oacute;n de las actividades preventivas derivadas de la Evaluaci&oacute;n de riesgos, indicando para cada actividad su responsable y plazos de ejecuci&oacute;n.&quot;}\" data-sheets-userformat=\"{&quot;2&quot;:771,&quot;3&quot;:{&quot;1&quot;:0},&quot;4&quot;:{&quot;1&quot;:2,&quot;2&quot;:16776960},&quot;11&quot;:4,&quot;12&quot;:0}\">- Se debe especificar el nombre de empresa, fecha y firma del responsable de la empresa.<br />- Debe contener la Planificaci&oacute;n de las actividades preventivas derivadas de la Evaluaci&oacute;n de riesgos, indicando para cada actividad su responsable y plazos de ejecuci&oacute;n.</span></p>",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:35.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529519"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529519",
                "uuid": "request-1885529519",
                "criteria": "<p><span data-sheets-value=\"{&quot;1&quot;:2,&quot;2&quot;:&quot;- Se debe especificar el nombre de empresa, fecha y firma del responsable de la empresa.\\n- Debe contener la Planificaci&oacute;n de las actividades preventivas derivadas de la Evaluaci&oacute;n de riesgos, indicando para cada actividad su responsable y plazos de ejecuci&oacute;n.&quot;}\" data-sheets-userformat=\"{&quot;2&quot;:771,&quot;3&quot;:{&quot;1&quot;:0},&quot;4&quot;:{&quot;1&quot;:2,&quot;2&quot;:16776960},&quot;11&quot;:4,&quot;12&quot;:0}\">- Se debe especificar el nombre de empresa, fecha y firma del responsable de la empresa.<br />- Debe contener la Planificaci&oacute;n de las actividades preventivas derivadas de la Evaluaci&oacute;n de riesgos, indicando para cada actividad su responsable y plazos de ejecuci&oacute;n.</span></p>",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": false,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "19": {
        "uid": 19,
        "name": "Póliza Seguro de Responsabilidad Civil",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 19
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529520": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Póliza Seguro de Responsabilidad Civil &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Póliza Seguro de Responsabilidad Civil",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": "0",
                    "grace_period": 0,
                    "example": null,
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        1,
                        2,
                        3,
                        4
                    ],
                    "labels": [],
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Póliza Seguro de Responsabilidad Civil",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 19
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117086"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "117086",
                    "upload_type": 0,
                    "validation_criteria": "- El mínimo de cobertura contratado debe ser de al menos 150000.\r\n- En caso de cambiar de póliza, deben actualizar el documento para que pueda validarse el recibo correspondiente. \r\n- La fecha debe coincidir con la del inicio de vigencia de la póliza.",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:36.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529520"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529520",
                "uuid": "request-1885529520",
                "criteria": "- El mínimo de cobertura contratado debe ser de al menos 150000.\r\n- En caso de cambiar de póliza, deben actualizar el documento para que pueda validarse el recibo correspondiente. \r\n- La fecha debe coincidir con la del inicio de vigencia de la póliza.",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": false,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "20": {
        "uid": 20,
        "name": "Recibo de pago Seguro de Responsabilidad Civil",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 20
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529521": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Recibo de pago Seguro de Responsabilidad Civil &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Recibo de pago Seguro de Responsabilidad Civil",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": "0",
                    "grace_period": 15,
                    "example": null,
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        1,
                        2,
                        3,
                        4
                    ],
                    "labels": [],
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": true,
                    "multiple": false,
                    "name": "Recibo de pago Seguro de Responsabilidad Civil",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 20
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117087"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "117087",
                    "upload_type": 0,
                    "validation_criteria": "- El recibo debe coincidir con el número de la póliza que se ha anexado en la aplicación, si se ha cambiado de póliza, debe actualizarse la misma en el apartado correspondiente ya que para poder revisar el recibo debe estar validada con anterioridad la Póliza.\r\n- Debe especificarse el periodo de validez. \r\n- Se darán por válidos certificados expedidos por la aseguradora siempre y cuando se indique el periodo de vigencia y que se está al corriente de pago.",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:36.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529521"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529521",
                "uuid": "request-1885529521",
                "criteria": "- El recibo debe coincidir con el número de la póliza que se ha anexado en la aplicación, si se ha cambiado de póliza, debe actualizarse la misma en el apartado correspondiente ya que para poder revisar el recibo debe estar validada con anterioridad la Póliza.\r\n- Debe especificarse el periodo de validez. \r\n- Se darán por válidos certificados expedidos por la aseguradora siempre y cuando se indique el periodo de vigencia y que se está al corriente de pago.",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": "15/04/2021",
                "duration": false,
                "grace_period": 15,
                "auto_organization": false,
                "extra_info": true,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "207": {
        "uid": 207,
        "name": "Evaluación de Riesgos",
        "description": "Documento que recoge los riesgos que puedan existir en todos y cada uno de los puestos de trabajo de la empresa y que puedan afectar a la seguridad y salud de los trabajadores.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 207
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529518": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Evaluación de Riesgos &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Evaluación de Riesgos",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": true,
                    "duration": "0",
                    "grace_period": 0,
                    "example": null,
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        2
                    ],
                    "labels": [],
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Evaluación de Riesgos",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 207
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117084"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "117084",
                    "upload_type": 0,
                    "validation_criteria": "- Para su revisión se debe tener en cuenta las actividades, riesgos y maquinas asignadas a la empresa.\r\n- El documento debe contener la estimación de los riesgos y estar firmada por el técnico  de PRL que lo realiza.\r\n- La fecha debe coincidir con la de su redacción.",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:36.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529518"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529518",
                "uuid": "request-1885529518",
                "criteria": "- Para su revisión se debe tener en cuenta las actividades, riesgos y maquinas asignadas a la empresa.\r\n- El documento debe contener la estimación de los riesgos y estar firmada por el técnico  de PRL que lo realiza.\r\n- La fecha debe coincidir con la de su redacción.",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": false,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "802": {
        "uid": 802,
        "name": "Certificado de estar al corriente de las obligaciones tributarias",
        "description": "Certificado emitido por la Agencia Tributaria  ",
        "image": {
            "url": "https://s3-eu-west-1.amazonaws.com/dokify-public/48b8bb6939d6758f49716dc9b0b8a96b-1436859588/cert-agencia-tributaria.jpg",
            "is_landscape": false
        },
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 802
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529522": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Certificado de estar al corriente de las obligaciones tributarias &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Certificado de estar al corriente de las obligaciones tributarias",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": [
                        "365",
                        "180",
                        "90"
                    ],
                    "grace_period": 0,
                    "example": null,
                    "expiration_conf": "365,180,90",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        4,
                        1,
                        2,
                        3
                    ],
                    "labels": [],
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Certificado de estar al corriente de las obligaciones tributarias",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 802
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117088"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "117088",
                    "upload_type": 0,
                    "validation_criteria": "- Que el documento pertenece a la empresa\r\n- Que en dicho documento queda reflejado que la empresa se encuentra al corriente de pago\r\n- Que la fecha de expedición se corresponde con la fecha de emisión del documento",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:37.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529522"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529522",
                "uuid": "request-1885529522",
                "criteria": "- Que el documento pertenece a la empresa\r\n- Que en dicho documento queda reflejado que la empresa se encuentra al corriente de pago\r\n- Que la fecha de expedición se corresponde con la fecha de emisión del documento",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": [
                    "365",
                    "180",
                    "90"
                ],
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": true,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "16269": {
        "uid": 16269,
        "name": "Acreditación recibí de Coordinación de Actividades Empresariales en materia de PRL centros de IKEA",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 16269
            }
        },
        "type": "reqtype",
        "requests": {
            "1885529527": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Acreditación recibí de Coordinación de Actividades Empresariales en materia de PRL centros de IKEA &laquo; CENTROS DE TRABAJO &laquo; Empresa",
                "nick": "Acreditación recibí de Coordinación de Actividades Empresariales en materia de PRL centros de IKEA",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": "0",
                    "grace_period": 0,
                    "example": {
                        "active": true,
                        "allowed_formats": [],
                        "company": {
                            "has_partner": true,
                            "is_own": true,
                            "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                            "name": "IKEA IBÉRICA S.A.",
                            "type": "company",
                            "uid": "102782"
                        },
                        "downloadable": false,
                        "attach_multiple": true,
                        "block_reattach": false,
                        "duration": "0",
                        "grace_period": 0,
                        "example": null,
                        "expiration_conf": "0",
                        "handler_companies": [
                            {
                                "uid": "102782"
                            }
                        ],
                        "in_trash": false,
                        "instanceof": "documento_atributo",
                        "is_certification": false,
                        "is_downloadable": true,
                        "is_own": true,
                        "kinds": [
                            0,
                            2,
                            3,
                            4
                        ],
                        "labels": [],
                        "level1": true,
                        "level2": true,
                        "level3": true,
                        "level4": true,
                        "mandatory": true,
                        "manual_expiring": false,
                        "multiple": false,
                        "name": "Acreditación recibí de Coordinación de Actividades Empresariales en materia de PRL centros de IKEA",
                        "origin": {
                            "uid": "2723",
                            "type": "organization",
                            "route": {
                                "name": "organization",
                                "params": {
                                    "organization": "2723"
                                }
                            },
                            "instanceof": "agrupamiento",
                            "name": "CENTROS DE TRABAJO",
                            "logo": null,
                            "context": "Empresa"
                        },
                        "parent": false,
                        "reference": {
                            "type": "0",
                            "company": false,
                            "chain": false,
                            "contracts": false,
                            "none": true
                        },
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 16269
                        },
                        "route": {
                            "name": "requirement",
                            "params": {
                                "requirement": "122106"
                            }
                        },
                        "target": "company",
                        "type": "requirement",
                        "uid": "122106",
                        "upload_type": 0,
                        "validation_criteria": "",
                        "can_have_attachment": true,
                        "fields": []
                    },
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [
                        0,
                        2,
                        3,
                        4,
                        5
                    ],
                    "labels": [],
                    "level1": false,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Acreditación recibí de Coordinación de Actividades Empresariales en materia de PRL centros de IKEA",
                    "origin": {
                        "uid": "2723",
                        "type": "organization",
                        "route": {
                            "name": "organization",
                            "params": {
                                "organization": "2723"
                            }
                        },
                        "instanceof": "agrupamiento",
                        "name": "CENTROS DE TRABAJO",
                        "logo": null,
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 16269
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "124644"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "124644",
                    "upload_type": 1,
                    "validation_criteria": "-Debe anexarse cumplimentada la plantilla disponible en dokify",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "CENTROS DE TRABAJO"
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "category": null,
                    "company": null,
                    "instanceof": "agrupamiento",
                    "name": "CENTROS DE TRABAJO",
                    "route": {
                        "name": "organization",
                        "params": {
                            "organization": 2723
                        }
                    },
                    "type": "organization",
                    "uid": 2723,
                    "hierarchy": null,
                    "mandatory": null,
                    "readonly": null,
                    "has_client_relation": false,
                    "notification": "",
                    "global_id": null,
                    "context": "Empresa"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885529527"
                    }
                },
                "short": "CENTROS DE TRABAJO &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1885529527",
                "uuid": "request-1885529527",
                "criteria": "-Debe anexarse cumplimentada la plantilla disponible en dokify",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": false,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    },
    "29503": {
        "uid": 29503,
        "name": "Recibí Información de riesgos a terceros COVID-19",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 29503
            }
        },
        "type": "reqtype",
        "requests": {
            "1890263860": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "activity": "",
                    "address": "C/ Reyes Católicos, 4 Nave 3",
                    "agreement": "",
                    "alerts": 0,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": false,
                    "can_access_leroy_ldap": false,
                    "can_access_external_visit": true,
                    "can_pay_for_contracts": null,
                    "can_suggest": false,
                    "capital_stock": 3005,
                    "checkbox": true,
                    "client_to_pay": null,
                    "commercial": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "company_homologation_enabled": null,
                    "completed": 11.11111111111111,
                    "connection": [
                        1
                    ],
                    "contact": {
                        "uid": "452331",
                        "name": "Mª CARMEN",
                        "fullname": "Mª CARMEN LAPEÑA LÓPEZ",
                        "email": "carmen@grupoaab.com",
                        "phone": "916625552",
                        "mobile": "",
                        "language": "es",
                        "locale": "es_ES.utf8"
                    },
                    "contract_homologation_enabled": false,
                    "contracts": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company"
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee&network=true&contracts=true"
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine&network=true&contracts=true"
                        }
                    },
                    "is_coordinator": 0,
                    "coordinator_access": false,
                    "corporation": {
                        "uid": null
                    },
                    "country": {
                        "uid": 174,
                        "name": "España"
                    },
                    "cp": "28108",
                    "cpv": null,
                    "docs": {
                        "pending": "8",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "env": {
                        "companies": {
                            "src": "/app/company/109773/counter?type=company",
                            "total": 1
                        },
                        "employees": {
                            "src": "/app/company/109773/counter?type=employee",
                            "total": 6
                        },
                        "machines": {
                            "src": "/app/company/109773/counter?type=machine",
                            "total": 2
                        },
                        "docs": {
                            "pending": 38,
                            "attached": 0,
                            "validated": 15,
                            "expired": 0,
                            "rejected": 0
                        },
                        "progress": 28.30188679245283,
                        "ok": false
                    },
                    "exports": [],
                    "files_quota": {
                        "used": 0,
                        "total": 0
                    },
                    "global_id": "d8864d60-bc7a-43e5-a7b5-7ef9d18854d8",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": false,
                    "has_maintenances": 0,
                    "has_products": 0,
                    "has_own_requirements": false,
                    "has_partner": false,
                    "has_transfer_pending": false,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": false,
                    "incorporation_date": {
                        "date": "1992-09-07 14:49:33.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": 0,
                    "is_client": false,
                    "is_contract": true,
                    "is_corporation": false,
                    "is_direct_client": false,
                    "is_homologation_candidate": true,
                    "is_login": false,
                    "is_manager": false,
                    "is_own": false,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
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
                    "legal_rep": "Mª CARMEN LAPEÑA",
                    "license_for_contracts": "0.000",
                    "license": {
                        "duration": 0,
                        "expiration": 0,
                        "is_enterprise": false,
                        "is_free": false,
                        "is_premium": true,
                        "is_temporary": false,
                        "is_renovable": false,
                        "is_expired": false,
                        "item_count": 0,
                        "name": "premium",
                        "timestamp": 0,
                        "type": 1,
                        "client_pay": false
                    },
                    "locale": "es_ES.utf8",
                    "logo": false,
                    "manager": {
                        "uid": null
                    },
                    "min_app_version": 2,
                    "module": 1,
                    "mutual_insurer_info": null,
                    "mutual_insurer": null,
                    "name": "AAB LIMPIEZAS MADRILEÑAS S.L.",
                    "network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false"
                        }
                    },
                    "num_clients": 1,
                    "num_works": 0,
                    "ok": false,
                    "only_network": {
                        "companies": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=company"
                        },
                        "employees": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=employee&own=false&excludeOwn=true"
                        },
                        "machines": {
                            "total": null,
                            "src": "/app/company/109773/counter?network=true&type=machine&own=false&excludeOwn=true"
                        }
                    },
                    "optimized_payment": false,
                    "payment_for_application": false,
                    "prevention_service": "B26252767",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 88.88888888888889,
                            "count": "8",
                            "total": 9
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 11.11111111111111,
                            "count": "1",
                            "total": 9
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 9
                        }
                    },
                    "read_only": false,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 109773
                        }
                    },
                    "shortname": "AAB LIMPIEZAS MADRILEÑAS",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4283,
                        "name": "Alcobendas"
                    },
                    "type": "company",
                    "uid": 109773,
                    "upload_limit": 52428800,
                    "uuid": "company-109773",
                    "validation_config": [],
                    "vat": "B80406960",
                    "visible": true,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Recibí Información de riesgos a terceros COVID-19 &laquo; IKEA IBÉRICA S.A. &laquo; Empresa",
                "nick": "Recibí Información de riesgos a terceros COVID-19",
                "requirement": {
                    "active": true,
                    "allowed_formats": [],
                    "company": {
                        "has_partner": true,
                        "is_own": true,
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "name": "IKEA IBÉRICA S.A.",
                        "type": "company",
                        "uid": "102782"
                    },
                    "downloadable": false,
                    "attach_multiple": true,
                    "block_reattach": false,
                    "duration": "0",
                    "grace_period": 0,
                    "example": {
                        "active": true,
                        "allowed_formats": [],
                        "company": {
                            "has_partner": true,
                            "is_own": true,
                            "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                            "name": "IKEA IBÉRICA S.A.",
                            "type": "company",
                            "uid": "102782"
                        },
                        "downloadable": false,
                        "attach_multiple": true,
                        "block_reattach": false,
                        "duration": "0",
                        "grace_period": 0,
                        "example": null,
                        "expiration_conf": "0",
                        "handler_companies": [
                            {
                                "uid": "102782"
                            }
                        ],
                        "in_trash": false,
                        "instanceof": "documento_atributo",
                        "is_certification": false,
                        "is_downloadable": true,
                        "is_own": true,
                        "kinds": [],
                        "labels": [],
                        "level1": true,
                        "level2": true,
                        "level3": true,
                        "level4": true,
                        "mandatory": true,
                        "manual_expiring": false,
                        "multiple": false,
                        "name": "Información de riesgos a terceros COVID-19",
                        "origin": {
                            "uid": "102782",
                            "type": "company",
                            "route": {
                                "name": "company",
                                "params": {
                                    "company": "102782"
                                }
                            },
                            "instanceof": "empresa",
                            "name": "IKEA IBÉRICA S.A.",
                            "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                            "context": "Empresa"
                        },
                        "parent": false,
                        "reference": {
                            "type": "0",
                            "company": false,
                            "chain": false,
                            "contracts": false,
                            "none": true
                        },
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 29505
                        },
                        "route": {
                            "name": "requirement",
                            "params": {
                                "requirement": "193761"
                            }
                        },
                        "target": "company",
                        "type": "requirement",
                        "uid": "193761",
                        "upload_type": 0,
                        "validation_criteria": "",
                        "can_have_attachment": true,
                        "fields": []
                    },
                    "expiration_conf": "0",
                    "handler_companies": [
                        {
                            "uid": "102782"
                        }
                    ],
                    "in_trash": false,
                    "instanceof": "documento_atributo",
                    "is_certification": false,
                    "is_downloadable": false,
                    "is_own": true,
                    "kinds": [],
                    "labels": [],
                    "level1": false,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Recibí Información de riesgos a terceros COVID-19",
                    "origin": {
                        "uid": "102782",
                        "type": "company",
                        "route": {
                            "name": "company",
                            "params": {
                                "company": "102782"
                            }
                        },
                        "instanceof": "empresa",
                        "name": "IKEA IBÉRICA S.A.",
                        "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                        "context": "Empresa"
                    },
                    "parent": false,
                    "reference": {
                        "type": "0",
                        "company": false,
                        "chain": false,
                        "contracts": false,
                        "none": true
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 29503
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "193763"
                        }
                    },
                    "target": "company",
                    "type": "requirement",
                    "uid": "193763",
                    "upload_type": 0,
                    "validation_criteria": "Debe anexar cumplimentada, la plantilla disponible en dokify.",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "Empresa",
                    "IKEA IBÉRICA S.A."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "activity": null,
                    "address": "Avenida Matapiñonera 9 \r\n28703",
                    "agreement": "",
                    "alerts": null,
                    "business_contact": null,
                    "business_group": null,
                    "can_access_aki_ldap": null,
                    "can_access_leroy_ldap": null,
                    "can_access_external_visit": null,
                    "can_pay_for_contracts": false,
                    "can_suggest": null,
                    "capital_stock": 19779500,
                    "checkbox": null,
                    "client_to_pay": null,
                    "commercial": "",
                    "company_homologation_enabled": null,
                    "completed": null,
                    "connection": null,
                    "contact": null,
                    "contract_homologation_enabled": false,
                    "contracts": null,
                    "is_coordinator": null,
                    "coordinator_access": null,
                    "corporation": {
                        "uid": null
                    },
                    "country": null,
                    "cp": "28703",
                    "cpv": null,
                    "docs": null,
                    "env": null,
                    "exports": null,
                    "files_quota": null,
                    "global_id": "d0d4e8fd-aaa9-48df-a89f-9817de14021e",
                    "has_custom_login": false,
                    "has_documents_sync_active": false,
                    "has_generated_invoice_not_paid": null,
                    "has_maintenances": null,
                    "has_products": null,
                    "has_own_requirements": null,
                    "has_partner": null,
                    "has_transfer_pending": null,
                    "header_image": "",
                    "is_homologated": null,
                    "homologation_ok": null,
                    "homologation_progress": null,
                    "in_trash": null,
                    "incorporation_date": {
                        "date": "1983-01-21 14:49:37.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "instanceof": "empresa",
                    "invoices_count": null,
                    "is_client": null,
                    "is_contract": null,
                    "is_corporation": false,
                    "is_direct_client": null,
                    "is_homologation_candidate": null,
                    "is_login": null,
                    "is_manager": false,
                    "is_own": null,
                    "is_referrer": false,
                    "is_self_controlled": true,
                    "is_validation_authority": false,
                    "is_validation_partner": false,
                    "kind": {
                        "0": "company",
                        "1": "requestable",
                        "kind": 0,
                        "is_company": true,
                        "is_self_employed": false,
                        "is_temp_agency": false
                    },
                    "labels": null,
                    "legal_rep": "",
                    "license_for_contracts": "0.000",
                    "license": null,
                    "locale": null,
                    "logo": "https://storage.googleapis.com/dokify-public/c7ea0f27d33dd4290c22350972501385-1501761456.jpg",
                    "manager": null,
                    "min_app_version": null,
                    "module": null,
                    "mutual_insurer_info": null,
                    "mutual_insurer": 4,
                    "name": "IKEA IBÉRICA S.A.",
                    "network": null,
                    "num_clients": null,
                    "num_works": null,
                    "ok": null,
                    "only_network": null,
                    "optimized_payment": false,
                    "payment_for_application": true,
                    "prevention_service": "-",
                    "progress": null,
                    "read_only": null,
                    "referrer_commissions": null,
                    "referrer": null,
                    "requests": null,
                    "route": {
                        "name": "company",
                        "params": {
                            "company": 102782
                        }
                    },
                    "shortname": "IKEA IBÉRICA",
                    "scope_of_action": null,
                    "state": {
                        "uid": 28,
                        "name": "Madrid"
                    },
                    "town": {
                        "uid": 4408,
                        "name": "San Sebastián de los Reyes"
                    },
                    "type": "company",
                    "uid": 102782,
                    "upload_limit": null,
                    "uuid": "company-102782",
                    "validation_config": null,
                    "vat": "A28812618",
                    "visible": null,
                    "company_homologation_without_documents": null,
                    "european_vat_question": null,
                    "has_shared_requirements": null,
                    "is_homologation_procurement": false,
                    "has_homologation_private_network": false,
                    "context": "Empresa"
                },
                "origin_is_handler": true,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1890263860"
                    }
                },
                "short": "IKEA IBÉRICA S.A. &laquo; Empresa",
                "trash": false,
                "type": "request",
                "uid": "1890263860",
                "uuid": "request-1890263860",
                "criteria": "Debe anexar cumplimentada, la plantilla disponible en dokify.",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": false,
                "attach_multiple": true,
                "attachment": false,
                "can_preview": false,
                "can_urgent": false,
                "urgent": false,
                "fileid": false
            }
        }
    }
}

```