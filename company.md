| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear invitación empresa](#-crear-invitación-empresa---post-appcompanyinvitationsend) | POST | `/app/company/invitation/send`
 [Listar grupos](#listar-grupos---post-appcompanygroupslist) | GET | `/app/company/groups/list`
| [Asignar Grupos](#asignar-grupos---post-appcompanyvatassigngroupsgroupgroupid1groupgroupid2) | POST | `/app/company/:vat/assign/groups?group[]=:groupId1&group[]=:groupId2`
| [Estado de la Contrata](#-estado-de-la-contrata---get-appcompanyvatstatus) | GET | `/app/company/:vat/status`
| [Anular todos los documentos](#anular-todos-los-documentos---post-appcompanyvatreqtyperejectall) | POST | `/app/company/:vat/reqtype/reject/all`
| [Listar asignaciones](#asignacion-empresa) | GET | `/app/company/:vat/asignments`
| [Información](#datos-asociados) | GET | `/app/company/:vat/info`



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
      },
      {
         "requirement":"SDS (Spanish) - 040142 PVA 88-03",
         "client":"Torraspapel S.A.",
         "origin":"040142 PVA 88-03",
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
         "requirement":"SDS (Spanish) - 040143 PVA 17\/99 L",
         "client":"Torraspapel S.A.",
         "origin":"040143 PVA 17\/99 L",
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
         "requirement":"SDS (Spanish) - 040838 BLANOSE 7H4CF",
         "client":"Torraspapel S.A.",
         "origin":"040838 BLANOSE 7H4CF",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"9004-32-4",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 042410 BISPHENOL A (S\/M) BB1000KG",
         "client":"Torraspapel S.A.",
         "origin":"042410 BISPHENOL A (S\/M) BB1000KG",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"Si",
            "CAS (dato num\u00e9rico)":"80-05-7",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"227",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 042468 BISPHENOL S BB1000KG",
         "client":"Torraspapel S.A.",
         "origin":"042468 BISPHENOL S BB1000KG",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"80-09-1",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 042965 DT03",
         "client":"Torraspapel S.A.",
         "origin":"042965 DT03",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"Si",
            "CAS (dato num\u00e9rico)":"232938-43-1",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"250",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 042434 Melamina (Mitsui)",
         "client":"Torraspapel S.A.",
         "origin":"042434 Melamina (Mitsui)",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"108-78-1",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"361",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 42447 Hique 2050",
         "client":"Torraspapel S.A.",
         "origin":"42447 Hique 2050",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"No",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"No"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 42967 EGTE",
         "client":"Torraspapel S.A.",
         "origin":"42967 EGTE",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"Si",
            "CAS (dato num\u00e9rico)":"54914-85-1",
            "Clasificado CLP (Si\/No)":"No",
            "FirePoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "FlashPoint (\u00baC) (dato num\u00e9rico)":"No aplicable",
            "Solido o m\u00e1s de 80% (Si\/No)":"Si"
         },
         "owner":"4ACTIONCHEM S.L."
      },
      {
         "requirement":"SDS (Spanish) - 042296 - Melamina (Basf) - 4ActionChem",
         "client":"Torraspapel S.A.",
         "origin":"042296 - Melamina (Basf) - 4ActionChem",
         "data":{
            "Adhesivo \/ Silicona (Si\/No)":"No",
            "ADR (Si\/No)":"No",
            "CAS (dato num\u00e9rico)":"108-78-1",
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