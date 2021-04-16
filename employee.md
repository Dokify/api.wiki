| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar empleados](#listar-empleados---get-empleadooffline) | GET | `/employee/offline`
| [Crear empleado](#-dar-de-alta-empleado---post-appemployee) | POST | `/app/employee` 
| [Status empleado](#status-empleado) | GET | `employee/:vat/status`
| [Listar asignaciones](#asignacion-empleado) | GET | `employee/:vat/assignments` 
| [Información](#datos-asociados) | GET | `employee/:vat/info` 
| [Documentos](#documentos) | GET | `/app/employee/:vat/docs`

-------------------

### Listar empleados - `GET /employee/offline`

Devuelve un listado en formato JSON de los empleados y los datos más relevantes de cada empleado.

Datos por cada empleado:
````
{
"Id_empleado_dokify":"
    nombre y apellidos,
    DNI,
    acreditado (0 ó 1)
"
}

Ejemplo:
{
"12":"
    Ramón García Sánchez,
    50602315F,
    0
"
}
``````

##### URL

https://dokify.net/app/employee/offline

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
void

##### Ejemplo Petición

Queremos obtener los empleados de la red de mi empresa, y su estado de acreditación.

GET
https://dokify.net/app/employee/offline

##### Ejemplo Respuesta

HTTP code: `200`

````
{
"12":"
    Ramón García Sánchez,
    50602315F,
    0
",
"210":"
    Juan Perez,
    50067954J,
    1
"
}
````

-------------------

### Status empleado - `GET /employee/:vat/status` <a id="status-empleado" />

Devuelve, en formato JSON, el estado de la documentación del empleado.

##### URL

https://dokify.net/app/employee/02880109A/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar el estado de la documentación del empleado con dni `02880109A`

##### Ejemplo Respuesta

HTTP code: `200`

```
{"status":false}
```

-------------------

### Asignaciones del empleado - `GET /employee/:vat/assignments` <a id="asignacion-empleado" />

Devuelve, en formato JSON, las asignaciones que tiene el empleado.

##### URL

https://dokify.net/app/employee/51415702F/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar el listado de las asignaciones que tiene el empleado con dni `51415702F`.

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
    "uid": 700296955,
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
    "uid": 700296957,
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
    "uid": 700296958,
    "has_all_documents_valid": -1
  }
]
```

-------------------

<h3 id="crearempleado"> Dar de alta empleado - `POST /app/employee`</h3>

Dar de alta un empleado en una empresa. Si ya existe en otra empresa se solicita la transferencia.

##### URL

https://dokify.net/app/employee

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
firstname|string|Nombre del empleado
surname|string|Apellido del empleado
vat|string|NIF del empleado
country|string|Identificador del país del empleado. Code number de la ISO 3166, por ejemplo España es 724. http://kirste.userpage.fu-berlin.de/diverse/doc/ISO_3166.html
email|string|Email del empleado (opcional)

#### Ejemplo Petición

Queremos invitar a un empleado con los siguientes datos:

- firstname: Pepe
- surname: Pérez
- vat: 123457890123
- country: 008
- email: prob2an345do12@correo.es

POST
https://dokify.net/app/employee

##### Ejemplo Respuesta

HTTP code: `201`

````json
{
    "firstname": "Pepe",
    "surname": "Pérez",
    "vat": "123457890123",
    "country": {
        "name": "Albania",
        "uid": "3"
    },
    "email": "prob2an345do12@correo.es",
    "kind": "new",
    "pending": false
}
````

Datos más relevantes en la respuesta:

**kind** (string): Podrá tener uno de estos 4 valores:

- "new": Si es el empelado es nuevo en el sistema.
- "restore": Si estaba en la papelera de mi empresa y no estaba activo en ninguna otra empresa.
- "transfer": Si el empleado ya existe en el sistema.
- "own": Si este empleado ya estaba activo en mi empresa.

**pending** (boolean): Si el empleado aún no está disponible porque se ha solicitado la transferencia a otra empresa vendrá con el valor 'true'.


-------------------

### Información de empleado - `GET /employee/:vat/info` <a id="datos-asociados" />

Devuelve, en formato JSON, la información del empleado, incluídos los datos asociados a los anexos.

##### URL

https://dokify.net/app/employee/58978568T/info

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | DNI del empleado

##### Ejemplo Petición

Se desea consultar la información del empleado con dni `58978568T`.

##### Ejemplo Respuesta

HTTP code: `200`

```
{
   "firstname":"Pablo",
   "logo":false,
   "name":"Pablo Prueba",
   "route":{
      "name":"employee",
      "params":{
         "employee":25791
      }
   },
   "type":"employee",
   "uid":25791,
   "uuid":"employee-25791",
   "vat":"58978568T",
   "companies":[
      {
         "name":"Empresa Prueba",
         "cif":"B06582753"
      }
   ],
   "extra_data":[
      {
         "requirement":"Formaci\u00f3n PRL Puesto de Trabajo",
         "client":"Gestion@te",
         "origin":"Mensajero",
         "data":{
            "Dato 01":"01 \u00f1apa",
            "Dato 02":"02",
            "Dato 03":"03"
         },
         "owner":"Empresa Prueba"
      }
   ]
}
```

-------------------

### Documentación de la empresa - `GET /company/:vat/docs` <a id="documentos" />

Devuelve, en formato JSON, todos los tipos de documento que se solicitan a la empresa. Para cada tipo de documento se listan todas las solicitudes con su información (estado, fecha de caducidad, etc.)

##### URL

https://dokify.net/app/employee/51415702F/docs

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | NIF del empleado
mandatory | int | (opcional) Valor "1" si queremos sólo los documentos obligatorios
pending | int | (opcional) Valor "1" si queremos sólo los documentos que tenemos pendientes de anexar

##### Ejemplo Petición

Se desea consultar los documentos obligatorios que le faltan por anexar al empleado con nif 51415702F.
GET https://dokify.dev/app/empleado/51415702F/docs?mandatory=1&pending=1

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "5": {
        "uid": 5,
        "name": "Justificante de informacion de riesgos del puesto de trabajo",
        "description": "Documento que firma el trabajador, donde certifica que está informado de los riesgos que tiene su puesto de trabajo. Al anexarlo, indica como Fecha de documento la fecha en la que firmó el trabajador.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 5
            }
        },
        "type": "reqtype",
        "requests": {
            "1885559471": {
                "allowed_formats": [],
                "checked": true,
                "certification": false,
                "company_ref": "109773",
                "company_ref_names": [
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "date_updated": false,
                "disabled": true,
                "element": {
                    "address": "",
                    "alerts": null,
                    "birth": false,
                    "can_suggest": true,
                    "checkbox": true,
                    "checkin": null,
                    "companies": [
                        {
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
                                "date": "1992-09-07 06:41:38.000000",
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
                            "has_homologation_private_network": false,
                            "employee": null
                        }
                    ],
                    "completed": 16.666666666666668,
                    "connection": [
                        1
                    ],
                    "contact": "",
                    "country": {
                        "uid": 174,
                        "code": "724",
                        "name": "España",
                        "language": "es",
                        "charCode": "ES"
                    },
                    "docs": {
                        "pending": "5",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "email": "",
                    "firstname": "Ángel",
                    "gender": "",
                    "has_pending_assignments": null,
                    "in_trash": false,
                    "instanceof": "empleado",
                    "is_login": false,
                    "is_own": false,
                    "is_preventive_resource": null,
                    "kind": [
                        "employee",
                        "requestable"
                    ],
                    "location": {
                        "lat": "50.1016",
                        "lng": "8.6285",
                        "at_workplace": false,
                        "active_checkin": false,
                        "allow": true
                    },
                    "logo": false,
                    "logo_url": null,
                    "manager": "0",
                    "mobile": "",
                    "module": 8,
                    "name": "Ángel Herreros Gómez",
                    "nif": "",
                    "ok": false,
                    "phone": "",
                    "postal": "0",
                    "professional_category": "",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 83.33333333333333,
                            "count": 5,
                            "total": 6
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 16.666666666666668,
                            "count": 1,
                            "total": 6
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        }
                    },
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "employee",
                        "params": {
                            "employee": 840791
                        }
                    },
                    "secretaryemail": "",
                    "signup_at": "15-10-2018",
                    "ss_number": "",
                    "state": null,
                    "suitable": true,
                    "surname": "Herreros Gómez",
                    "town": null,
                    "transferable": false,
                    "trash_companies": [],
                    "type": "employee",
                    "uid": 840791,
                    "unit": "",
                    "uuid": "employee-840791",
                    "vat": "51415702F",
                    "num_clients": 0,
                    "timezone": "",
                    "tz_offset": -1,
                    "locale": "es_ES",
                    "ua": false,
                    "read_only": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Justificante de informacion de riesgos del puesto de trabajo &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Justificante de informacion de riesgos del puesto de trabajo",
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
                    "kinds": [],
                    "labels": [],
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": true,
                    "name": "Justificante de informacion de riesgos del puesto de trabajo",
                    "origin": {
                        "uid": "72109",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "72109"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "MANTENIMIENTO EN INSTALACIONES",
                        "logo": null,
                        "context": "PUESTOS DE TRABAJO"
                    },
                    "parent": false,
                    "reference": {
                        "type": "1",
                        "company": true,
                        "chain": false,
                        "contracts": false,
                        "none": false
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 5
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "128591"
                        }
                    },
                    "target": "employee",
                    "type": "requirement",
                    "uid": "128591",
                    "upload_type": 0,
                    "validation_criteria": "<p>-Debe estar firmado por el empleado</p>\r\n<p>-La fecha debe coincidir con la del documento</p>\r\n<p>-En el caso de empleados de ETT, deber&aacute; indicarse la empresa usuaria en el documento</p>",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "active": true,
                    "can_access_folders": null,
                    "category": false,
                    "company": null,
                    "coordinator": null,
                    "has_client_relation": null,
                    "related_client": null,
                    "description": "",
                    "has_shared_requirements": null,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "PUESTOS DE TRABAJO"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885559471"
                    }
                },
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "trash": false,
                "type": "request",
                "uid": "1885559471",
                "uuid": "request-1885559471",
                "criteria": "<p>-Debe estar firmado por el empleado</p>\r\n<p>-La fecha debe coincidir con la del documento</p>\r\n<p>-En el caso de empleados de ETT, deber&aacute; indicarse la empresa usuaria en el documento</p>",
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
    "7": {
        "uid": 7,
        "name": "Certificado de Entrega de Equipos de Protección Individual",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 7
            }
        },
        "type": "reqtype",
        "requests": {
            "1885559470": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": "109773",
                "company_ref_names": [
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "address": "",
                    "alerts": null,
                    "birth": false,
                    "can_suggest": true,
                    "checkbox": true,
                    "checkin": null,
                    "companies": [
                        {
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
                                "date": "1992-09-07 06:41:42.000000",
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
                            "has_homologation_private_network": false,
                            "employee": null
                        }
                    ],
                    "completed": 16.666666666666668,
                    "connection": [
                        1
                    ],
                    "contact": "",
                    "country": {
                        "uid": 174,
                        "code": "724",
                        "name": "España",
                        "language": "es",
                        "charCode": "ES"
                    },
                    "docs": {
                        "pending": "5",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "email": "",
                    "firstname": "Ángel",
                    "gender": "",
                    "has_pending_assignments": null,
                    "in_trash": false,
                    "instanceof": "empleado",
                    "is_login": false,
                    "is_own": false,
                    "is_preventive_resource": null,
                    "kind": [
                        "employee",
                        "requestable"
                    ],
                    "location": {
                        "lat": "50.1016",
                        "lng": "8.6285",
                        "at_workplace": false,
                        "active_checkin": false,
                        "allow": true
                    },
                    "logo": false,
                    "logo_url": null,
                    "manager": "0",
                    "mobile": "",
                    "module": 8,
                    "name": "Ángel Herreros Gómez",
                    "nif": "",
                    "ok": false,
                    "phone": "",
                    "postal": "0",
                    "professional_category": "",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 83.33333333333333,
                            "count": 5,
                            "total": 6
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 16.666666666666668,
                            "count": 1,
                            "total": 6
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        }
                    },
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "employee",
                        "params": {
                            "employee": 840791
                        }
                    },
                    "secretaryemail": "",
                    "signup_at": "15-10-2018",
                    "ss_number": "",
                    "state": null,
                    "suitable": true,
                    "surname": "Herreros Gómez",
                    "town": null,
                    "transferable": false,
                    "trash_companies": [],
                    "type": "employee",
                    "uid": 840791,
                    "unit": "",
                    "uuid": "employee-840791",
                    "vat": "51415702F",
                    "num_clients": 0,
                    "timezone": "",
                    "tz_offset": -1,
                    "locale": "es_ES",
                    "ua": false,
                    "read_only": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Certificado de Entrega de Equipos de Protección Individual &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Certificado de Entrega de Equipos de Protección Individual",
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
                        "name": "Certificado de Entrega de Equipos de Protección Individual",
                        "origin": {
                            "uid": "2724",
                            "type": "organization",
                            "route": {
                                "name": "organization",
                                "params": {
                                    "organization": "2724"
                                }
                            },
                            "instanceof": "agrupamiento",
                            "name": "PUESTOS DE TRABAJO",
                            "logo": null,
                            "context": "Empresa"
                        },
                        "parent": false,
                        "reference": {
                            "type": "1",
                            "company": true,
                            "chain": false,
                            "contracts": false,
                            "none": false
                        },
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 7
                        },
                        "route": {
                            "name": "requirement",
                            "params": {
                                "requirement": "129516"
                            }
                        },
                        "target": "employee",
                        "type": "requirement",
                        "uid": "129516",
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
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Certificado de Entrega de Equipos de Protección Individual",
                    "origin": {
                        "uid": "72109",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "72109"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "MANTENIMIENTO EN INSTALACIONES",
                        "logo": null,
                        "context": "PUESTOS DE TRABAJO"
                    },
                    "parent": false,
                    "reference": {
                        "type": "1",
                        "company": true,
                        "chain": false,
                        "contracts": false,
                        "none": false
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 7
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "119522"
                        }
                    },
                    "target": "employee",
                    "type": "requirement",
                    "uid": "119522",
                    "upload_type": 0,
                    "validation_criteria": "<p>- Debe estar firmado por el empleado.</p>\r\n<p>- La fecha debe coincidir con la del documento.</p>\r\n<p>- Se debe entregar los equipos de protecci&oacute;n individual que aparecen en la Evaluaci&oacute;n de riesgos, para poder revisar el certificado debe estar validada con anterioridad dicha Evaluaci&oacute;n de riesgos.</p>\r\n<p>- Para su revisi&oacute;n se debe tener en cuenta los riesgos y m&aacute;quinas asignados al trabajador.</p>\r\n<p>- En caso de no necesitar en los centros del cliente el listado de epis que aparece en la evaluaci&oacute;n, el t&eacute;cnico deber&aacute; especificarlo en un documento firmado por &eacute;l mismo o por el responsable de la empresa.</p>\r\n<p>- En el caso de empleados de ETT, deber&aacute; indicarse la empresa usuaria en el documento.</p>",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "active": true,
                    "can_access_folders": null,
                    "category": false,
                    "company": null,
                    "coordinator": null,
                    "has_client_relation": null,
                    "related_client": null,
                    "description": "",
                    "has_shared_requirements": null,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "PUESTOS DE TRABAJO"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885559470"
                    }
                },
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "trash": false,
                "type": "request",
                "uid": "1885559470",
                "uuid": "request-1885559470",
                "criteria": "<p>- Debe estar firmado por el empleado.</p>\r\n<p>- La fecha debe coincidir con la del documento.</p>\r\n<p>- Se debe entregar los equipos de protecci&oacute;n individual que aparecen en la Evaluaci&oacute;n de riesgos, para poder revisar el certificado debe estar validada con anterioridad dicha Evaluaci&oacute;n de riesgos.</p>\r\n<p>- Para su revisi&oacute;n se debe tener en cuenta los riesgos y m&aacute;quinas asignados al trabajador.</p>\r\n<p>- En caso de no necesitar en los centros del cliente el listado de epis que aparece en la evaluaci&oacute;n, el t&eacute;cnico deber&aacute; especificarlo en un documento firmado por &eacute;l mismo o por el responsable de la empresa.</p>\r\n<p>- En el caso de empleados de ETT, deber&aacute; indicarse la empresa usuaria en el documento.</p>",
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
    "23": {
        "uid": 23,
        "name": "Reconocimiento Médico",
        "description": "Documento con el examen médico que se realiza para averiguar el estado de salud del empleado, orientado a prevenir los riesgos laborales. El reconocimiento médico será el adecuado al puesto de trabajo de que se trate.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 23
            }
        },
        "type": "reqtype",
        "requests": {
            "1885559468": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": "109773",
                "company_ref_names": [
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "address": "",
                    "alerts": null,
                    "birth": false,
                    "can_suggest": true,
                    "checkbox": true,
                    "checkin": null,
                    "companies": [
                        {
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
                                "date": "1992-09-07 06:41:45.000000",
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
                            "has_homologation_private_network": false,
                            "employee": null
                        }
                    ],
                    "completed": 16.666666666666668,
                    "connection": [
                        1
                    ],
                    "contact": "",
                    "country": {
                        "uid": 174,
                        "code": "724",
                        "name": "España",
                        "language": "es",
                        "charCode": "ES"
                    },
                    "docs": {
                        "pending": "5",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "email": "",
                    "firstname": "Ángel",
                    "gender": "",
                    "has_pending_assignments": null,
                    "in_trash": false,
                    "instanceof": "empleado",
                    "is_login": false,
                    "is_own": false,
                    "is_preventive_resource": null,
                    "kind": [
                        "employee",
                        "requestable"
                    ],
                    "location": {
                        "lat": "50.1016",
                        "lng": "8.6285",
                        "at_workplace": false,
                        "active_checkin": false,
                        "allow": true
                    },
                    "logo": false,
                    "logo_url": null,
                    "manager": "0",
                    "mobile": "",
                    "module": 8,
                    "name": "Ángel Herreros Gómez",
                    "nif": "",
                    "ok": false,
                    "phone": "",
                    "postal": "0",
                    "professional_category": "",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 83.33333333333333,
                            "count": 5,
                            "total": 6
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 16.666666666666668,
                            "count": 1,
                            "total": 6
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        }
                    },
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "employee",
                        "params": {
                            "employee": 840791
                        }
                    },
                    "secretaryemail": "",
                    "signup_at": "15-10-2018",
                    "ss_number": "",
                    "state": null,
                    "suitable": true,
                    "surname": "Herreros Gómez",
                    "town": null,
                    "transferable": false,
                    "trash_companies": [],
                    "type": "employee",
                    "uid": 840791,
                    "unit": "",
                    "uuid": "employee-840791",
                    "vat": "51415702F",
                    "num_clients": 0,
                    "timezone": "",
                    "tz_offset": -1,
                    "locale": "es_ES",
                    "ua": false,
                    "read_only": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Reconocimiento Médico &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Reconocimiento Médico",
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
                        "name": "Renuncia reconocimiento médico",
                        "origin": {
                            "uid": "2724",
                            "type": "organization",
                            "route": {
                                "name": "organization",
                                "params": {
                                    "organization": "2724"
                                }
                            },
                            "instanceof": "agrupamiento",
                            "name": "PUESTOS DE TRABAJO",
                            "logo": null,
                            "context": "Empresa"
                        },
                        "parent": false,
                        "reference": {
                            "type": "1",
                            "company": true,
                            "chain": false,
                            "contracts": false,
                            "none": false
                        },
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 23
                        },
                        "route": {
                            "name": "requirement",
                            "params": {
                                "requirement": "129515"
                            }
                        },
                        "target": "employee",
                        "type": "requirement",
                        "uid": "129515",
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
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": true,
                    "multiple": false,
                    "name": "Reconocimiento Médico",
                    "origin": {
                        "uid": "72109",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "72109"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "MANTENIMIENTO EN INSTALACIONES",
                        "logo": null,
                        "context": "PUESTOS DE TRABAJO"
                    },
                    "parent": false,
                    "reference": {
                        "type": "1",
                        "company": true,
                        "chain": false,
                        "contracts": false,
                        "none": false
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 23
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117112"
                        }
                    },
                    "target": "employee",
                    "type": "requirement",
                    "uid": "117112",
                    "upload_type": 0,
                    "validation_criteria": "- El documento debe ser emitido por un SPA, entidad sanitaria o similar y debe estar firmado por el facultativo que realiza el reconocimiento, conteniendo los protocolos aplicados. \r\n- Se aceptan renuncias siempre que estén firmadas por el trabajador. No se aceptan citaciones ni aptos provisionales.\r\n- En caso de tener algún riesgo o maquinaria asignada no se aceptaran renuncias.",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "active": true,
                    "can_access_folders": null,
                    "category": false,
                    "company": null,
                    "coordinator": null,
                    "has_client_relation": null,
                    "related_client": null,
                    "description": "",
                    "has_shared_requirements": null,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "PUESTOS DE TRABAJO"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885559468"
                    }
                },
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "trash": false,
                "type": "request",
                "uid": "1885559468",
                "uuid": "request-1885559468",
                "criteria": "- El documento debe ser emitido por un SPA, entidad sanitaria o similar y debe estar firmado por el facultativo que realiza el reconocimiento, conteniendo los protocolos aplicados. \r\n- Se aceptan renuncias siempre que estén firmadas por el trabajador. No se aceptan citaciones ni aptos provisionales.\r\n- En caso de tener algún riesgo o maquinaria asignada no se aceptaran renuncias.",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": "16/04/2021",
                "duration": false,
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
    "3541": {
        "uid": 3541,
        "name": "Formacion de Riesgos del Puesto",
        "description": "Formación de Riesgos Laborales que recibe el trabajador al entrar en una empresa, adecuado y específico para el puesto de trabajo que va a desempeñar. Al anexarlo, indica como Fecha de documento la fecha de la formación.",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 3541
            }
        },
        "type": "reqtype",
        "requests": {
            "1885559469": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": "109773",
                "company_ref_names": [
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "address": "",
                    "alerts": null,
                    "birth": false,
                    "can_suggest": true,
                    "checkbox": true,
                    "checkin": null,
                    "companies": [
                        {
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
                                "date": "1992-09-07 06:41:48.000000",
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
                            "has_homologation_private_network": false,
                            "employee": null
                        }
                    ],
                    "completed": 16.666666666666668,
                    "connection": [
                        1
                    ],
                    "contact": "",
                    "country": {
                        "uid": 174,
                        "code": "724",
                        "name": "España",
                        "language": "es",
                        "charCode": "ES"
                    },
                    "docs": {
                        "pending": "5",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "email": "",
                    "firstname": "Ángel",
                    "gender": "",
                    "has_pending_assignments": null,
                    "in_trash": false,
                    "instanceof": "empleado",
                    "is_login": false,
                    "is_own": false,
                    "is_preventive_resource": null,
                    "kind": [
                        "employee",
                        "requestable"
                    ],
                    "location": {
                        "lat": "50.1016",
                        "lng": "8.6285",
                        "at_workplace": false,
                        "active_checkin": false,
                        "allow": true
                    },
                    "logo": false,
                    "logo_url": null,
                    "manager": "0",
                    "mobile": "",
                    "module": 8,
                    "name": "Ángel Herreros Gómez",
                    "nif": "",
                    "ok": false,
                    "phone": "",
                    "postal": "0",
                    "professional_category": "",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 83.33333333333333,
                            "count": 5,
                            "total": 6
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 16.666666666666668,
                            "count": 1,
                            "total": 6
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        }
                    },
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "employee",
                        "params": {
                            "employee": 840791
                        }
                    },
                    "secretaryemail": "",
                    "signup_at": "15-10-2018",
                    "ss_number": "",
                    "state": null,
                    "suitable": true,
                    "surname": "Herreros Gómez",
                    "town": null,
                    "transferable": false,
                    "trash_companies": [],
                    "type": "employee",
                    "uid": 840791,
                    "unit": "",
                    "uuid": "employee-840791",
                    "vat": "51415702F",
                    "num_clients": 0,
                    "timezone": "",
                    "tz_offset": -1,
                    "locale": "es_ES",
                    "ua": false,
                    "read_only": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Formacion de Riesgos del Puesto &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "nick": "Formacion de Riesgos del Puesto",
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
                    "kinds": [],
                    "labels": [],
                    "level1": true,
                    "level2": true,
                    "level3": true,
                    "level4": true,
                    "mandatory": true,
                    "manual_expiring": false,
                    "multiple": false,
                    "name": "Formacion de Riesgos del Puesto",
                    "origin": {
                        "uid": "72109",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "72109"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "MANTENIMIENTO EN INSTALACIONES",
                        "logo": null,
                        "context": "PUESTOS DE TRABAJO"
                    },
                    "parent": false,
                    "reference": {
                        "type": "1",
                        "company": true,
                        "chain": false,
                        "contracts": false,
                        "none": false
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 3541
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "117146"
                        }
                    },
                    "target": "employee",
                    "type": "requirement",
                    "uid": "117146",
                    "upload_type": 0,
                    "validation_criteria": "- Debe ser una formación adecuada a la actividad asignada en dokify , contener el temario del curso o especificar claramente la formación del mismo y estar firmada por el técnico de prevención que lo imparte, indicando su nombre y apellidos, excepto en el caso de los SPAs u organismos autorizados, que se darán por validas firmas sin necesidad de nombre y apellidos.\r\n- La fecha debe coincidir con la de realización del curso.\r\n- Se darán por válidas las siguientes formaciones\r\n   - Formación impartida por la propia empresa/SPA/SPP/SPM, según el art. 19 de la LPRL, debe indicarse en el documento el nombre de la misma.\r\n   - 2º ciclo de 20 horas según el convenio de la empresa (Construcción, Metal, ...)\r\n   - 2º ciclo de formación específico (6 horas) según el convenio de la empresa (Construcción, Metal, ...), siempre que se anexe junto con el 2º ciclo de 20 horas o bien el nivel básico de PRL (50/60 horas).",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "MANTENIMIENTO EN INSTALACIONES",
                    "PUESTOS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "active": true,
                    "can_access_folders": null,
                    "category": false,
                    "company": null,
                    "coordinator": null,
                    "has_client_relation": null,
                    "related_client": null,
                    "description": "",
                    "has_shared_requirements": null,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "PUESTOS DE TRABAJO"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885559469"
                    }
                },
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; PUESTOS DE TRABAJO &laquo; MANTENIMIENTO EN INSTALACIONES",
                "trash": false,
                "type": "request",
                "uid": "1885559469",
                "uuid": "request-1885559469",
                "criteria": "- Debe ser una formación adecuada a la actividad asignada en dokify , contener el temario del curso o especificar claramente la formación del mismo y estar firmada por el técnico de prevención que lo imparte, indicando su nombre y apellidos, excepto en el caso de los SPAs u organismos autorizados, que se darán por validas firmas sin necesidad de nombre y apellidos.\r\n- La fecha debe coincidir con la de realización del curso.\r\n- Se darán por válidas las siguientes formaciones\r\n   - Formación impartida por la propia empresa/SPA/SPP/SPM, según el art. 19 de la LPRL, debe indicarse en el documento el nombre de la misma.\r\n   - 2º ciclo de 20 horas según el convenio de la empresa (Construcción, Metal, ...)\r\n   - 2º ciclo de formación específico (6 horas) según el convenio de la empresa (Construcción, Metal, ...), siempre que se anexe junto con el 2º ciclo de 20 horas o bien el nivel básico de PRL (50/60 horas).",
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
    "17369": {
        "uid": 17369,
        "name": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 17369
            }
        },
        "type": "reqtype",
        "requests": {
            "1885559467": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": "109773",
                "company_ref_names": [
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "address": "",
                    "alerts": null,
                    "birth": false,
                    "can_suggest": true,
                    "checkbox": true,
                    "checkin": null,
                    "companies": [
                        {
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
                                "date": "1992-09-07 06:41:48.000000",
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
                            "has_homologation_private_network": false,
                            "employee": null
                        }
                    ],
                    "completed": 16.666666666666668,
                    "connection": [
                        1
                    ],
                    "contact": "",
                    "country": {
                        "uid": 174,
                        "code": "724",
                        "name": "España",
                        "language": "es",
                        "charCode": "ES"
                    },
                    "docs": {
                        "pending": "5",
                        "attached": 0,
                        "validated": "1",
                        "expired": 0,
                        "rejected": 0
                    },
                    "email": "",
                    "firstname": "Ángel",
                    "gender": "",
                    "has_pending_assignments": null,
                    "in_trash": false,
                    "instanceof": "empleado",
                    "is_login": false,
                    "is_own": false,
                    "is_preventive_resource": null,
                    "kind": [
                        "employee",
                        "requestable"
                    ],
                    "location": {
                        "lat": "50.1016",
                        "lng": "8.6285",
                        "at_workplace": false,
                        "active_checkin": false,
                        "allow": true
                    },
                    "logo": false,
                    "logo_url": null,
                    "manager": "0",
                    "mobile": "",
                    "module": 8,
                    "name": "Ángel Herreros Gómez",
                    "nif": "",
                    "ok": false,
                    "phone": "",
                    "postal": "0",
                    "professional_category": "",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 83.33333333333333,
                            "count": 5,
                            "total": 6
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 16.666666666666668,
                            "count": 1,
                            "total": 6
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 6
                        }
                    },
                    "requests": {
                        "labels": []
                    },
                    "route": {
                        "name": "employee",
                        "params": {
                            "employee": 840791
                        }
                    },
                    "secretaryemail": "",
                    "signup_at": "15-10-2018",
                    "ss_number": "",
                    "state": null,
                    "suitable": true,
                    "surname": "Herreros Gómez",
                    "town": null,
                    "transferable": false,
                    "trash_companies": [],
                    "type": "employee",
                    "uid": 840791,
                    "unit": "",
                    "uuid": "employee-840791",
                    "vat": "51415702F",
                    "num_clients": 0,
                    "timezone": "",
                    "tz_offset": -1,
                    "locale": "es_ES",
                    "ua": false,
                    "read_only": false
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; CENTROS DE TRABAJO &laquo; IKEA SAN SEBASTIAN DE LOS REYES",
                "nick": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA",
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
                    "downloadable": {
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
                        "name": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA",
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
                            "type": "1",
                            "company": true,
                            "chain": false,
                            "contracts": false,
                            "none": false
                        },
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 16267
                        },
                        "route": {
                            "name": "requirement",
                            "params": {
                                "requirement": "122059"
                            }
                        },
                        "target": "employee",
                        "type": "requirement",
                        "uid": "122059",
                        "upload_type": 0,
                        "validation_criteria": "",
                        "can_have_attachment": true,
                        "fields": [],
                        "request": {
                            "allowed_formats": [],
                            "checked": false,
                            "certification": false,
                            "company_ref": "109773",
                            "company_ref_names": [
                                "AAB LIMPIEZAS MADRILEÑAS S.L."
                            ],
                            "date_updated": false,
                            "disabled": false,
                            "element": {
                                "address": "",
                                "alerts": null,
                                "birth": false,
                                "can_suggest": true,
                                "checkbox": true,
                                "checkin": null,
                                "companies": [
                                    {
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
                                            "date": "1992-09-07 06:41:48.000000",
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
                                        "has_homologation_private_network": false,
                                        "employee": null
                                    }
                                ],
                                "completed": 16.666666666666668,
                                "connection": [
                                    1
                                ],
                                "contact": "",
                                "country": {
                                    "uid": 174,
                                    "code": "724",
                                    "name": "España",
                                    "language": "es",
                                    "charCode": "ES"
                                },
                                "docs": {
                                    "pending": "5",
                                    "attached": 0,
                                    "validated": "1",
                                    "expired": 0,
                                    "rejected": 0
                                },
                                "email": "",
                                "firstname": "Ángel",
                                "gender": "",
                                "has_pending_assignments": null,
                                "in_trash": false,
                                "instanceof": "empleado",
                                "is_login": false,
                                "is_own": false,
                                "is_preventive_resource": null,
                                "kind": [
                                    "employee",
                                    "requestable"
                                ],
                                "location": {
                                    "lat": "50.1016",
                                    "lng": "8.6285",
                                    "at_workplace": false,
                                    "active_checkin": false,
                                    "allow": true
                                },
                                "logo": false,
                                "logo_url": null,
                                "manager": "0",
                                "mobile": "",
                                "module": 8,
                                "name": "Ángel Herreros Gómez",
                                "nif": "",
                                "ok": false,
                                "phone": "",
                                "postal": "0",
                                "professional_category": "",
                                "progress": {
                                    "pending": {
                                        "name": "pending",
                                        "percent": 83.33333333333333,
                                        "count": 5,
                                        "total": 6
                                    },
                                    "attached": {
                                        "name": "attached",
                                        "percent": 0,
                                        "count": 0,
                                        "total": 6
                                    },
                                    "validated": {
                                        "name": "validated",
                                        "percent": 16.666666666666668,
                                        "count": 1,
                                        "total": 6
                                    },
                                    "expired": {
                                        "name": "expired",
                                        "percent": 0,
                                        "count": 0,
                                        "total": 6
                                    },
                                    "rejected": {
                                        "name": "rejected",
                                        "percent": 0,
                                        "count": 0,
                                        "total": 6
                                    }
                                },
                                "requests": {
                                    "labels": []
                                },
                                "route": {
                                    "name": "employee",
                                    "params": {
                                        "employee": 840791
                                    }
                                },
                                "secretaryemail": "",
                                "signup_at": "15-10-2018",
                                "ss_number": "",
                                "state": null,
                                "suitable": true,
                                "surname": "Herreros Gómez",
                                "town": null,
                                "transferable": false,
                                "trash_companies": [],
                                "type": "employee",
                                "uid": 840791,
                                "unit": "",
                                "uuid": "employee-840791",
                                "vat": "51415702F",
                                "num_clients": 0,
                                "timezone": "",
                                "tz_offset": -1,
                                "locale": "es_ES",
                                "ua": false,
                                "read_only": false
                            },
                            "group_ref": null,
                            "instanceof": "solicituddocumento",
                            "name": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; CENTROS DE TRABAJO &laquo; Empresa",
                            "nick": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA",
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
                                "name": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA",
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
                                    "type": "1",
                                    "company": true,
                                    "chain": false,
                                    "contracts": false,
                                    "none": false
                                },
                                "replicate": 0,
                                "requirement_type": {
                                    "uid": 16267
                                },
                                "route": {
                                    "name": "requirement",
                                    "params": {
                                        "requirement": "122059"
                                    }
                                },
                                "target": "employee",
                                "type": "requirement",
                                "uid": "122059",
                                "upload_type": 0,
                                "validation_criteria": "",
                                "can_have_attachment": true,
                                "fields": []
                            },
                            "requesters": [
                                "Empresa",
                                "CENTROS DE TRABAJO",
                                "AAB LIMPIEZAS MADRILEÑAS S.L."
                            ],
                            "status_code": 1,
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
                                    "request": "1885559472"
                                }
                            },
                            "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; CENTROS DE TRABAJO &laquo; Empresa",
                            "trash": false,
                            "type": "request",
                            "uid": "1885559472",
                            "uuid": "request-1885559472",
                            "criteria": "",
                            "class": "attached",
                            "status": "Anexado",
                            "load": "obligatorio",
                            "manual_conf_expiring": false,
                            "duration": false,
                            "grace_period": 0,
                            "auto_organization": false,
                            "extra_info": false,
                            "attach_multiple": true,
                            "attachment": {
                                "can_preview": true,
                                "can_urgent": true,
                                "date": "01/01/1970",
                                "date_updated": false,
                                "delayed_status": false,
                                "expire": false,
                                "expire_timestamp": 0,
                                "fields": [],
                                "fileId": null,
                                "full_valid": false,
                                "has_validation": false,
                                "hexcolor": "3366FF",
                                "is_near_expire": false,
                                "is_near_reject": false,
                                "is_renovation": false,
                                "is_urgent": false,
                                "load": "05/03/2021",
                                "name": "NB%20SEGURIDAD%20todas%20las%20tiendas.pdf",
                                "request": false,
                                "requestable": {
                                    "type": "company"
                                },
                                "requestString": "CENTROS DE TRABAJO &laquo; Empresa",
                                "requirement": {
                                    "active": true,
                                    "alias": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA",
                                    "allowed_formats": null,
                                    "attach_multiple": true,
                                    "block_reattach": false,
                                    "auto_organization": null,
                                    "duration": null,
                                    "example": null,
                                    "expiration_conf": "0",
                                    "fields": null,
                                    "grace_period": 0,
                                    "global_id": null,
                                    "is_downloadable": true,
                                    "mandatory": true,
                                    "manual_conf_expiring": null,
                                    "manual_expiring": false,
                                    "name": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA",
                                    "origin": null,
                                    "handler_companies": null,
                                    "origin_is_handler": null,
                                    "owner": null,
                                    "reference": null,
                                    "replicate": 0,
                                    "requirement_type": {
                                        "uid": 16267
                                    },
                                    "route": null,
                                    "target": "8",
                                    "type": "requirement",
                                    "uid": 122059,
                                    "uuid": "requirement-122059",
                                    "validation_criteria": ""
                                },
                                "reviewed": false,
                                "reviews": [],
                                "status": 1,
                                "type": "attachment",
                                "uid": 3633193,
                                "update": 1614958065,
                                "uuid": "attachment-3633193",
                                "uploaded_at": 1614954465,
                                "instanceof": "anexo_empresa"
                            },
                            "can_preview": true,
                            "can_urgent": true,
                            "urgent": false,
                            "fileid": null
                        }
                    },
                    "attach_multiple": true,
                    "block_reattach": true,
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
                        "name": "Normas básicas de Seguridad Laboral y Evacuación en centros de IKEA",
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
                            "type": "1",
                            "company": true,
                            "chain": false,
                            "contracts": false,
                            "none": false
                        },
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 16267
                        },
                        "route": {
                            "name": "requirement",
                            "params": {
                                "requirement": "122059"
                            }
                        },
                        "target": "employee",
                        "type": "requirement",
                        "uid": "122059",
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
                    "name": "Recibí Normas Básicas De Seguridad Laboral Y Evacuación En Centros De IKEA",
                    "origin": {
                        "uid": "73433",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "73433"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "IKEA SAN SEBASTIAN DE LOS REYES",
                        "logo": null,
                        "context": "CENTROS DE TRABAJO"
                    },
                    "parent": {
                        "uid": "124646"
                    },
                    "reference": {
                        "type": "1",
                        "company": true,
                        "chain": false,
                        "contracts": false,
                        "none": false
                    },
                    "replicate": 0,
                    "requirement_type": {
                        "uid": 17369
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "124659"
                        }
                    },
                    "target": "employee",
                    "type": "requirement",
                    "uid": "124659",
                    "upload_type": 0,
                    "validation_criteria": "-Debe anexarse cumplimentada la plantilla disponible en dokify",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "IKEA SAN SEBASTIAN DE LOS REYES",
                    "CENTROS DE TRABAJO",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "status_code": 0,
                "ok": false,
                "open": false,
                "origin": {
                    "active": true,
                    "can_access_folders": null,
                    "category": "workplaces",
                    "company": null,
                    "coordinator": null,
                    "has_client_relation": null,
                    "related_client": null,
                    "description": "",
                    "has_shared_requirements": null,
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
                    "can_edit_address": true,
                    "can_edit_duration": false,
                    "start_date": null,
                    "end_date": null,
                    "about_expire_email_date": null,
                    "expired_email_date": null,
                    "completed_percentage": 0,
                    "address": "Plaza del Comercio S/N, Centro Comercial Megapark, 28701 San Sebastián de los Reyes (Madrid)",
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "CENTROS DE TRABAJO"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885559467"
                    }
                },
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; CENTROS DE TRABAJO &laquo; IKEA SAN SEBASTIAN DE LOS REYES",
                "trash": false,
                "type": "request",
                "uid": "1885559467",
                "uuid": "request-1885559467",
                "criteria": "-Debe anexarse cumplimentada la plantilla disponible en dokify",
                "class": "pending",
                "status": "Sin anexar",
                "load": "obligatorio",
                "manual_conf_expiring": false,
                "duration": false,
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
    }
}
```
