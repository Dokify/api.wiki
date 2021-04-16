| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar máquinas](#listar-máuinas---get-checkin) | GET | `/machine/offline`
| [Status máquina](#status-maquina) | GET | `/machine/:vat/status`
| [Listar asignaciones](#asignacion-maquina) | GET | `machine/:vat/assignments` 
| [Información](#datos-asociados) | GET | `machine/:vat/info` 
| [Documentos](#documentos) | GET | `/app/machine/:vat/docs`

-------------------

### Listar máquinas - `GET /machine/offline`

Devuelve un listado en formato JSON de las máquinas y los datos más relevantes de cada máquina.

Datos por cada máquina:
````
{
"Id_máquina_dokify":"
    matrícula,
    nombre,
    modelo,
    nº de serie,
    acreditado (0 ó 1)
"
}

Ejemplo:
{
"2745":"
    4857TGP,
    Vehiculo comercial,
    Opel,
    GH65J4GJ9ASR12G,
    0
"
}
``````

##### URL

https://dokify.net/app/machine/offline

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
void

##### Ejemplo Petición

Queremos obtener las máquinas de la red de mi empresa, y su estado de acreditación.

GET
https://dokify.net/app/machine/offline

##### Ejemplo Respuesta

HTTP code: `200`

````
{
"2745":"
    4857TGP,
    Vehiculo comercial,
    Opel,
    GH65J4GJ9ASR12G,
    0
",
"22071":"
    6258QRT,
    Grúa,
    Volvo,
    132JH798132G8,
    0
",
"23171":"
    7859OIO,
    Camión,
    Volvo,
    5119FSW,
    0
"
}
````

-------------------

### Status máquina - `GET /machine/:vat/status` <a id="status-maquina" />

Devuelve, en formato JSON, el estado de la documentación de la máquina.

##### URL

https://dokify.net/app/machine/6305-HSW/status

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

##### Ejemplo Petición

Se desea consultar el estado de la documentación de la máquina con matrícula `6305-HSW`

##### Ejemplo Respuesta

HTTP code: `200`

```
{"status":false}
```

-------------------

### Asignaciones de la máquina - `GET /machine/:vat/assignments` <a id="asignacion-maquina" />

Devuelve, en formato JSON, las asignaciones que tiene la máquina.

##### URL

https://dokify.net/app/machine/1136-FLZ/assignments

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

##### Ejemplo Petición

Se desea consultar el listado de asignaciones que tiene la máquina con matrícula `1136-FLZ`.

##### Ejemplo Respuesta

HTTP code: `200`

```
```

-------------------

### Información de máquina - `GET /machine/:vat/info` <a id="datos-asociados" />

Devuelve, en formato JSON, la información de la máquina, incluídos los datos asociados a los anexos.

##### URL

https://dokify.net/app/machine/12345ZXC/info

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina

##### Ejemplo Petición

Se desea consultar la información de la máquina con matrícula `12345ZXC`.

##### Ejemplo Respuesta

HTTP code: `200`

```
{
   "manufacture":1603152000,
   "model":"123412341234",
   "name":"Mi maquina",
   "plate":"1234ZXC",
   "serial":"123412341234",
   "type":"machine",
   "uid":89506,
   "uuid":"machine-89506",
   "companies":[
      {
         "name":"Dokify Demo","cif":"50546166D"
      },
      {
         "name":"SE\u00d1ALIZACIONES PE\u00d1A, S.L.",
         "cif":"B32271256"
      }
   ],
   "extra_data":[
      {
         "requirement":"Certificado de revisión organismo OCA",
         "client":"ENAG\u00c1S TRANSPORTE, S.A.U.",
         "owner":"F-Consulting",
         "origin":"CISTERNA",
         "data":{
            "Capacidad":"fconsultin",
            "Tecnología aislamiento":"aksjdfkas98948!!#"
         }
      },
      {
         "requirement":"Certificado de revisión organismo OCA",
         "client":"ENAG\u00c1S TRANSPORTE, S.A.U.",
         "owner":"ENAG\u00c1S TRANSPORTE, S.A.U.",
         "origin":"CISTERNA",
         "data":{
            "Capacidad":"Holi\u00f1\u00f1\u00f1",
            "Tecnologída aislamiento":"trikitrí"
         }
      }
   ]
}
```

-------------------

### Documentación de la máquina - `GET /machine/:vat/docs` <a id="documentos" />

Devuelve, en formato JSON, todos los tipos de documento que se solicitan a la máquina. Para cada tipo de documento se listan todas las solicitudes con su información (estado, fecha de caducidad, etc.)

##### URL

https://dokify.net/app/machine/6305-HSW/docs

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat | string | Matrícula de la máquina
mandatory | int | (opcional) Valor "1" si queremos sólo los documentos obligatorios
pending | int | (opcional) Valor "1" si queremos sólo los documentos que tenemos pendientes de anexar

##### Ejemplo Petición

Se desea consultar los documentos obligatorios que le faltan por anexar a la máquina con matrícula 6305-HSW.
GET https://dokify.dev/app/machine/6305-HSW/docs?mandatory=1&pending=1

##### Ejemplo Respuesta

HTTP code: `200`

```json
{
    "167": {
        "uid": 167,
        "name": "Permiso de Circulacion",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 167
            }
        },
        "type": "reqtype",
        "requests": {
            "1885681180": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": true,
                "disabled": false,
                "element": {
                    "alerts": false,
                    "can_suggest": true,
                    "checkbox": true,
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
                                "date": "1992-09-07 05:57:10.000000",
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
                            "machine": {
                                "ok": true,
                                "combined_ok": false
                            }
                        }
                    ],
                    "completed": 100,
                    "connection": [
                        1
                    ],
                    "createdAt": null,
                    "docs": {
                        "pending": 0,
                        "attached": 0,
                        "validated": "4",
                        "expired": 0,
                        "rejected": 0
                    },
                    "manufacture": 846547200,
                    "manufacturedAt": {
                        "date": "1996-10-29 00:00:00.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "model": "MAN/M05",
                    "module": 14,
                    "name": "CAMIÓN",
                    "in_trash": false,
                    "instanceof": "maquina",
                    "is_login": false,
                    "is_own": false,
                    "kind": [
                        "machine",
                        "requestable"
                    ],
                    "ok": true,
                    "plate": "6305-HSW",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 100,
                            "count": "4",
                            "total": 4
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        }
                    },
                    "requests": null,
                    "read_only": false,
                    "route": {
                        "name": "machine",
                        "params": {
                            "machine": "78539"
                        }
                    },
                    "serial": "WMAM05C170Y027026",
                    "suitable": true,
                    "type": "machine",
                    "trash_companies": [],
                    "uid": 78539,
                    "uuid": "machine-78539",
                    "num_clients_no_optimized_payment": null,
                    "num_clients_optimized_payment": null,
                    "num_clients": 0
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Permiso de Circulacion &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Permiso de Circulacion",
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
                    "name": "Permiso de Circulacion",
                    "origin": {
                        "uid": "75348",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "75348"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "CAMIÓN CISTERNA",
                        "logo": null,
                        "context": "TIPOS DE MAQUINARIA"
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
                        "uid": 167
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "130011"
                        }
                    },
                    "target": "machine",
                    "type": "requirement",
                    "uid": "130011",
                    "upload_type": 0,
                    "validation_criteria": "-Se debe adjuntar el permiso de circulación del vehículo",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA"
                ],
                "status_code": 2,
                "ok": true,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "TIPOS DE MAQUINARIA"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885681180"
                    }
                },
                "short": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "trash": false,
                "type": "request",
                "uid": "1885681180",
                "uuid": "request-1885681180",
                "criteria": "-Se debe adjuntar el permiso de circulación del vehículo",
                "class": "validated",
                "status": "Validado",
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
                    "date": "20/09/2013",
                    "date_updated": true,
                    "delayed_status": false,
                    "expire": false,
                    "expire_timestamp": 0,
                    "fields": [],
                    "fileId": "5be97c75dd862533562921",
                    "full_valid": true,
                    "has_validation": true,
                    "hexcolor": "3366FF",
                    "is_near_expire": false,
                    "is_near_reject": false,
                    "is_renovation": false,
                    "is_urgent": false,
                    "load": "12/11/2018",
                    "name": "PERMISO CIRCULACION.pdf",
                    "request": {
                        "uid": "1885681180",
                        "name": "Permiso de Circulacion &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                        "short_name": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA"
                    },
                    "requestable": {
                        "type": "machine"
                    },
                    "requestString": "IKEA IBÉRICA S.A. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                    "requirement": {
                        "active": true,
                        "alias": "Permiso de Circulacion",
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
                        "is_downloadable": false,
                        "mandatory": true,
                        "manual_conf_expiring": null,
                        "manual_expiring": false,
                        "name": "Permiso de Circulacion",
                        "origin": null,
                        "handler_companies": null,
                        "origin_is_handler": null,
                        "owner": null,
                        "reference": null,
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 167
                        },
                        "route": null,
                        "target": "14",
                        "type": "requirement",
                        "uid": 130011,
                        "uuid": "requirement-130011",
                        "validation_criteria": "-Se debe adjuntar el permiso de circulación del vehículo"
                    },
                    "reviewed": false,
                    "reviews": [],
                    "status": 2,
                    "type": "attachment",
                    "uid": 446862,
                    "update": 1542044837,
                    "uuid": "attachment-446862",
                    "uploaded_at": 1542028405,
                    "instanceof": "anexo_maquina"
                },
                "can_preview": true,
                "can_urgent": false,
                "urgent": false,
                "fileid": "5be97c75dd862533562921"
            }
        }
    },
    "169": {
        "uid": 169,
        "name": "Inspección Técnica de Vehiculos (ITV)",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 169
            }
        },
        "type": "reqtype",
        "requests": {
            "1885681178": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "alerts": false,
                    "can_suggest": true,
                    "checkbox": true,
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
                                "date": "1992-09-07 05:57:10.000000",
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
                            "machine": {
                                "ok": true,
                                "combined_ok": false
                            }
                        }
                    ],
                    "completed": 100,
                    "connection": [
                        1
                    ],
                    "createdAt": null,
                    "docs": {
                        "pending": 0,
                        "attached": 0,
                        "validated": "4",
                        "expired": 0,
                        "rejected": 0
                    },
                    "manufacture": 846547200,
                    "manufacturedAt": {
                        "date": "1996-10-29 00:00:00.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "model": "MAN/M05",
                    "module": 14,
                    "name": "CAMIÓN",
                    "in_trash": false,
                    "instanceof": "maquina",
                    "is_login": false,
                    "is_own": false,
                    "kind": [
                        "machine",
                        "requestable"
                    ],
                    "ok": true,
                    "plate": "6305-HSW",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 100,
                            "count": "4",
                            "total": 4
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        }
                    },
                    "requests": null,
                    "read_only": false,
                    "route": {
                        "name": "machine",
                        "params": {
                            "machine": "78539"
                        }
                    },
                    "serial": "WMAM05C170Y027026",
                    "suitable": true,
                    "type": "machine",
                    "trash_companies": [],
                    "uid": 78539,
                    "uuid": "machine-78539",
                    "num_clients_no_optimized_payment": null,
                    "num_clients_optimized_payment": null,
                    "num_clients": 0
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Inspección Técnica de Vehiculos (ITV) &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Inspección Técnica de Vehiculos (ITV)",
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
                    "manual_expiring": true,
                    "multiple": false,
                    "name": "Inspección Técnica de Vehiculos (ITV)",
                    "origin": {
                        "uid": "75348",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "75348"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "CAMIÓN CISTERNA",
                        "logo": null,
                        "context": "TIPOS DE MAQUINARIA"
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
                        "uid": 169
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "130009"
                        }
                    },
                    "target": "machine",
                    "type": "requirement",
                    "uid": "130009",
                    "upload_type": 0,
                    "validation_criteria": "-La fecha debe coincidir con la de inicio y fin de la ITV",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA"
                ],
                "status_code": 2,
                "ok": true,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "TIPOS DE MAQUINARIA"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885681178"
                    }
                },
                "short": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "trash": false,
                "type": "request",
                "uid": "1885681178",
                "uuid": "request-1885681178",
                "criteria": "-La fecha debe coincidir con la de inicio y fin de la ITV",
                "class": "validated",
                "status": "Validado",
                "load": "obligatorio",
                "manual_conf_expiring": "16/04/2021",
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": true,
                "attach_multiple": true,
                "attachment": {
                    "can_preview": true,
                    "can_urgent": false,
                    "date": "05/11/2020",
                    "date_updated": false,
                    "delayed_status": false,
                    "expire": "11/05/2021",
                    "expire_timestamp": 1620691200,
                    "fields": [],
                    "fileId": "5fad4c7c944cb937803729",
                    "full_valid": true,
                    "has_validation": true,
                    "hexcolor": "FF5A00",
                    "is_near_expire": false,
                    "is_near_reject": false,
                    "is_renovation": false,
                    "is_urgent": false,
                    "load": "12/11/2020",
                    "name": "ITV 6305 HSW.pdf",
                    "request": {
                        "uid": "1885681178",
                        "name": "Inspección Técnica de Vehiculos (ITV) &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                        "short_name": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA"
                    },
                    "requestable": {
                        "type": "machine"
                    },
                    "requestString": "IKEA IBÉRICA S.A. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                    "requirement": {
                        "active": true,
                        "alias": "Inspección Técnica de Vehiculos (ITV)",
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
                        "is_downloadable": false,
                        "mandatory": true,
                        "manual_conf_expiring": null,
                        "manual_expiring": true,
                        "name": "Inspección Técnica de Vehiculos (ITV)",
                        "origin": null,
                        "handler_companies": null,
                        "origin_is_handler": null,
                        "owner": null,
                        "reference": null,
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 169
                        },
                        "route": null,
                        "target": "14",
                        "type": "requirement",
                        "uid": 130009,
                        "uuid": "requirement-130009",
                        "validation_criteria": "-La fecha debe coincidir con la de inicio y fin de la ITV"
                    },
                    "reviewed": false,
                    "reviews": [],
                    "status": 2,
                    "type": "attachment",
                    "uid": 531100,
                    "update": 1605227208,
                    "uuid": "attachment-531100",
                    "uploaded_at": 1605192828,
                    "instanceof": "anexo_maquina"
                },
                "can_preview": true,
                "can_urgent": false,
                "urgent": false,
                "fileid": "5fad4c7c944cb937803729"
            }
        }
    },
    "170": {
        "uid": 170,
        "name": "Ficha Técnica",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 170
            }
        },
        "type": "reqtype",
        "requests": {
            "1885681177": {
                "allowed_formats": [],
                "checked": false,
                "certification": false,
                "company_ref": false,
                "company_ref_names": [],
                "date_updated": false,
                "disabled": false,
                "element": {
                    "alerts": false,
                    "can_suggest": true,
                    "checkbox": true,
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
                                "date": "1992-09-07 05:57:11.000000",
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
                            "machine": {
                                "ok": true,
                                "combined_ok": false
                            }
                        }
                    ],
                    "completed": 100,
                    "connection": [
                        1
                    ],
                    "createdAt": null,
                    "docs": {
                        "pending": 0,
                        "attached": 0,
                        "validated": "4",
                        "expired": 0,
                        "rejected": 0
                    },
                    "manufacture": 846547200,
                    "manufacturedAt": {
                        "date": "1996-10-29 00:00:00.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "model": "MAN/M05",
                    "module": 14,
                    "name": "CAMIÓN",
                    "in_trash": false,
                    "instanceof": "maquina",
                    "is_login": false,
                    "is_own": false,
                    "kind": [
                        "machine",
                        "requestable"
                    ],
                    "ok": true,
                    "plate": "6305-HSW",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 100,
                            "count": "4",
                            "total": 4
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        }
                    },
                    "requests": null,
                    "read_only": false,
                    "route": {
                        "name": "machine",
                        "params": {
                            "machine": "78539"
                        }
                    },
                    "serial": "WMAM05C170Y027026",
                    "suitable": true,
                    "type": "machine",
                    "trash_companies": [],
                    "uid": 78539,
                    "uuid": "machine-78539",
                    "num_clients_no_optimized_payment": null,
                    "num_clients_optimized_payment": null,
                    "num_clients": 0
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Ficha Técnica &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Ficha Técnica",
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
                    "name": "Ficha Técnica",
                    "origin": {
                        "uid": "75348",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "75348"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "CAMIÓN CISTERNA",
                        "logo": null,
                        "context": "TIPOS DE MAQUINARIA"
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
                        "uid": 170
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "130008"
                        }
                    },
                    "target": "machine",
                    "type": "requirement",
                    "uid": "130008",
                    "upload_type": 0,
                    "validation_criteria": "-Debe adjuntarse la ficha técnica del vehículo",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA"
                ],
                "status_code": 2,
                "ok": true,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "TIPOS DE MAQUINARIA"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885681177"
                    }
                },
                "short": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "trash": false,
                "type": "request",
                "uid": "1885681177",
                "uuid": "request-1885681177",
                "criteria": "-Debe adjuntarse la ficha técnica del vehículo",
                "class": "validated",
                "status": "Validado",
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
                    "date": "19/09/2013",
                    "date_updated": false,
                    "delayed_status": false,
                    "expire": false,
                    "expire_timestamp": 0,
                    "fields": [],
                    "fileId": "5be97d4a1ec02583832547",
                    "full_valid": true,
                    "has_validation": true,
                    "hexcolor": "000000",
                    "is_near_expire": false,
                    "is_near_reject": false,
                    "is_renovation": false,
                    "is_urgent": false,
                    "load": "12/11/2018",
                    "name": "FICHA TECNICA.pdf",
                    "request": {
                        "uid": "1885681177",
                        "name": "Ficha Técnica &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                        "short_name": "TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA"
                    },
                    "requestable": {
                        "type": "machine"
                    },
                    "requestString": "IKEA IBÉRICA S.A. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                    "requirement": {
                        "active": true,
                        "alias": "Ficha Técnica",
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
                        "is_downloadable": false,
                        "mandatory": true,
                        "manual_conf_expiring": null,
                        "manual_expiring": false,
                        "name": "Ficha Técnica",
                        "origin": null,
                        "handler_companies": null,
                        "origin_is_handler": null,
                        "owner": null,
                        "reference": null,
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 170
                        },
                        "route": null,
                        "target": "14",
                        "type": "requirement",
                        "uid": 130008,
                        "uuid": "requirement-130008",
                        "validation_criteria": "-Debe adjuntarse la ficha técnica del vehículo"
                    },
                    "reviewed": false,
                    "reviews": [],
                    "status": 2,
                    "type": "attachment",
                    "uid": 446864,
                    "update": 1542045178,
                    "uuid": "attachment-446864",
                    "uploaded_at": 1542028618,
                    "instanceof": "anexo_maquina"
                },
                "can_preview": true,
                "can_urgent": false,
                "urgent": false,
                "fileid": "5be97d4a1ec02583832547"
            }
        }
    },
    "171": {
        "uid": 171,
        "name": "Seguro Obligatorio",
        "description": "",
        "image": null,
        "default_date_criteria": "Esta fecha corresponde al primer día de validez del documento. Se empleará para calcular su caducidad.",
        "is_public": true,
        "route": {
            "name": "reqtype",
            "params": {
                "reqtype": 171
            }
        },
        "type": "reqtype",
        "requests": {
            "1885681179": {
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
                    "alerts": false,
                    "can_suggest": true,
                    "checkbox": true,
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
                                "date": "1992-09-07 05:57:11.000000",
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
                            "machine": {
                                "ok": true,
                                "combined_ok": false
                            }
                        }
                    ],
                    "completed": 100,
                    "connection": [
                        1
                    ],
                    "createdAt": null,
                    "docs": {
                        "pending": 0,
                        "attached": 0,
                        "validated": "4",
                        "expired": 0,
                        "rejected": 0
                    },
                    "manufacture": 846547200,
                    "manufacturedAt": {
                        "date": "1996-10-29 00:00:00.000000",
                        "timezone_type": 3,
                        "timezone": "UTC"
                    },
                    "model": "MAN/M05",
                    "module": 14,
                    "name": "CAMIÓN",
                    "in_trash": false,
                    "instanceof": "maquina",
                    "is_login": false,
                    "is_own": false,
                    "kind": [
                        "machine",
                        "requestable"
                    ],
                    "ok": true,
                    "plate": "6305-HSW",
                    "progress": {
                        "pending": {
                            "name": "pending",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "attached": {
                            "name": "attached",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "validated": {
                            "name": "validated",
                            "percent": 100,
                            "count": "4",
                            "total": 4
                        },
                        "expired": {
                            "name": "expired",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        },
                        "rejected": {
                            "name": "rejected",
                            "percent": 0,
                            "count": 0,
                            "total": 4
                        }
                    },
                    "requests": null,
                    "read_only": false,
                    "route": {
                        "name": "machine",
                        "params": {
                            "machine": "78539"
                        }
                    },
                    "serial": "WMAM05C170Y027026",
                    "suitable": true,
                    "type": "machine",
                    "trash_companies": [],
                    "uid": 78539,
                    "uuid": "machine-78539",
                    "num_clients_no_optimized_payment": null,
                    "num_clients_optimized_payment": null,
                    "num_clients": 0
                },
                "group_ref": null,
                "instanceof": "solicituddocumento",
                "name": "Seguro Obligatorio &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "nick": "Seguro Obligatorio",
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
                    "manual_expiring": true,
                    "multiple": true,
                    "name": "Seguro Obligatorio",
                    "origin": {
                        "uid": "75348",
                        "type": "group",
                        "route": {
                            "name": "group",
                            "params": {
                                "group": "75348"
                            }
                        },
                        "instanceof": "agrupador",
                        "name": "CAMIÓN CISTERNA",
                        "logo": null,
                        "context": "TIPOS DE MAQUINARIA"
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
                        "uid": 171
                    },
                    "route": {
                        "name": "requirement",
                        "params": {
                            "requirement": "130010"
                        }
                    },
                    "target": "machine",
                    "type": "requirement",
                    "uid": "130010",
                    "upload_type": 0,
                    "validation_criteria": "-Será válido subir solamente el recibo de pago del seguro siempre y cuando aparezcan reflejados los datos de la máquina\r\n-Será válida la póliza del seguro más el recibo de pago",
                    "can_have_attachment": true,
                    "fields": []
                },
                "requesters": [
                    "CAMIÓN CISTERNA",
                    "TIPOS DE MAQUINARIA",
                    "AAB LIMPIEZAS MADRILEÑAS S.L."
                ],
                "status_code": 2,
                "ok": true,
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
                    "is_relevant": false,
                    "in_progress": true,
                    "context": "TIPOS DE MAQUINARIA"
                },
                "origin_is_handler": false,
                "route": {
                    "name": "request",
                    "params": {
                        "request": "1885681179"
                    }
                },
                "short": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                "trash": false,
                "type": "request",
                "uid": "1885681179",
                "uuid": "request-1885681179",
                "criteria": "-Será válido subir solamente el recibo de pago del seguro siempre y cuando aparezcan reflejados los datos de la máquina\r\n-Será válida la póliza del seguro más el recibo de pago",
                "class": "validated",
                "status": "Validado",
                "load": "obligatorio",
                "manual_conf_expiring": "16/04/2021",
                "duration": false,
                "grace_period": 0,
                "auto_organization": false,
                "extra_info": true,
                "attach_multiple": true,
                "attachment": {
                    "can_preview": true,
                    "can_urgent": false,
                    "date": "01/04/2021",
                    "date_updated": false,
                    "delayed_status": false,
                    "expire": "01/10/2021",
                    "expire_timestamp": 1633046400,
                    "fields": [],
                    "fileId": "606c430713056806839343",
                    "full_valid": true,
                    "has_validation": true,
                    "hexcolor": "FFCC33",
                    "is_near_expire": false,
                    "is_near_reject": false,
                    "is_renovation": false,
                    "is_urgent": false,
                    "load": "06/04/2021",
                    "name": "6305HSW.pdf",
                    "request": {
                        "uid": "1885681179",
                        "name": "Seguro Obligatorio &laquo; AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                        "short_name": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA"
                    },
                    "requestable": {
                        "type": "machine"
                    },
                    "requestString": "AAB LIMPIEZAS MADRILEÑAS S.L. &laquo; IKEA IBÉRICA S.A. &laquo; TIPOS DE MAQUINARIA &laquo; CAMIÓN CISTERNA",
                    "requirement": {
                        "active": true,
                        "alias": "Seguro Obligatorio",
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
                        "is_downloadable": false,
                        "mandatory": true,
                        "manual_conf_expiring": null,
                        "manual_expiring": true,
                        "name": "Seguro Obligatorio",
                        "origin": null,
                        "handler_companies": null,
                        "origin_is_handler": null,
                        "owner": null,
                        "reference": null,
                        "replicate": 0,
                        "requirement_type": {
                            "uid": 171
                        },
                        "route": null,
                        "target": "14",
                        "type": "requirement",
                        "uid": 130010,
                        "uuid": "requirement-130010",
                        "validation_criteria": "-Será válido subir solamente el recibo de pago del seguro siempre y cuando aparezcan reflejados los datos de la máquina\r\n-Será válida la póliza del seguro más el recibo de pago"
                    },
                    "reviewed": false,
                    "reviews": [],
                    "status": 2,
                    "type": "attachment",
                    "uid": 554975,
                    "update": 1617736571,
                    "uuid": "attachment-554975",
                    "uploaded_at": 1617707783,
                    "instanceof": "anexo_maquina"
                },
                "can_preview": true,
                "can_urgent": false,
                "urgent": false,
                "fileid": "606c430713056806839343"
            }
        }
    }
}
```