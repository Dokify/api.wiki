| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Empleados de una empresa](#obtener-empleados-de-una-empresa---get-appcompanyemployees)| GET | `/app/company/employees?company[]=:cif1&company[]=:cif2`
| [Network de una empresa](#obtener-la-red-de-contrataci%C3%B3n-de-una-empresa---get-appcompanynetwork) | GET | `/app/company/network?company[]=:cif1&company[]=:cif2`
| [Información de un empleado](#obtener-información-de-un-empleado---get-appemployeeididclientcif1clientcif2) | GET | `/app/employee/id/:id?client[]=:cif1&client[]=:cif2`

-------------------

### Obtener empleados de una empresa - `GET /app/company/employees?company[]=:cif1&company[]=:cif2`

Obtener los empleados de una empresa pudiendo filtrar la búsqueda por nombre, apellidos o DNI del mismo.

##### Autenticación
Requiere autenticación OAuth Client Credentials Grant Type

##### URL

https://app.dokify.net/app/company/employees?company[]=:cif1&company[]=:cif2

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
company|array|CIFs de las empresas de las que queramos obtener los empleados|Sí
q|string|filtra la búsqueda por nombre, apellidos o DNI del empleado|No
client|array|CIFs de los clientes. Sólo se mostrarán aquellos empleados a los que se haya dado visibilidad para dichos clientes|No

##### Parámetros de paginación

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
page|entero|Indica el número de página a partir de la cual se requieren los resultados. La primera página empieza desde 0. Por defecto, el valor es 0|No
size|entero|Indica el número de elementos a obtener. Por defecto, el valor es 10|No
order|string|Indica la propiedad por la que se ordena y el orden, separados por coma. Los campos contemplados para ordenar son uid, firstname, surname,name, vat. Ejemplo: name,asc. Por defecto se ordenan por firstname |No

##### Ejemplo Petición

Queremos obtener los empleados de la empresa con CIF B15076086 y filtrar entre aquellos que se llamen Juan

GET
https://app.dokify.net/app/company/employees?company[]=B15076086&q=Juan&page=0&size=10&sort=name,asc


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "links": [
        {
            "rel": "first",
            "href": "https://app.dokify.net/app/company/employees?company[]=B15076086&page=0&size=10&sort=name,asc"
        },
        {
            "rel": "self",
            "href": "https://app.dokify.net/app/company/employees?company[]=B15076086&page=0&size=10&sort=name,asc"
        },
        {
            "rel": "next",
            "href": "https://app.dokify.net/app/company/employees?company[]=B15076086&page=1&size=10&sort=name,asc"
        },
        {
            "rel": "last",
            "href": "https://app.dokify.net/app/company/employees?company[]=B15076086&page=3&size=10&sort=name,asc"
        }
    ],
    "employees": [
        {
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
            "firstname": "32323",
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
            "name": "32323 23233232",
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
                    "employee": 848282
                }
            },
            "secretaryemail": null,
            "signup_at": null,
            "ss_number": null,
            "state": null,
            "suitable": null,
            "surname": "23233232",
            "town": null,
            "transferable": null,
            "trash_companies": null,
            "type": "employee",
            "uid": 848282,
            "unit": null,
            "uuid": "employee-848282",
            "vat": "2323332",
            "num_clients": null,
            "timezone": null,
            "tz_offset": null,
            "locale": null,
            "ua": null
        },
        ...
    ],
    "page": {
        "size": 10,
        "totalElements": 40,
        "totalPages": 4,
        "number": 0
    }
}
````

##### Ejemplo Respuesta con Éxito sin resultados

HTTP code: `200`

````
{
    "links": [
        {
            "rel": "first",
            "href": "https://app.dokify.net/app/company/employees?company[]=B15076086&page=0&size=10&sort=name,asc"
        }
    ],
    "employees": [],
    "page": {
        "size": 10,
        "totalElements": 0,
        "totalPages": 0,
        "number": 0
    }
}
````

##### Respuesta Not Found

Cuando no se encuentra la empresa indicada en el parámetro de la ruta compamny de la petición

HTTP code: `404`

##### Respuesta Prohibido

HTTP code: `403`


-------------------

### Obtener la red de contratación de una empresa - `GET /app/company/network?company[]=:cif1&company[]=:cif2`

Obtener la red de contratación de una empresa pudiendo filtrar la búsqueda por nombre o CIF de una empresa perteneciente a la red.

##### Autenticación
Requiere autenticación OAuth Client Credentials Grant Type

##### URL

https://app.dokify.net/app/company/network?company[]=:cif1&company[]=:cif2

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
company|array|CIFs de las empresas de las que queramos obtener la red de empresas|Sí
q|string|filtra la búsqueda por nombre o CIF de una empresa perteneciente a la red|No

##### Parámetros de paginación

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
page|entero|Indica el número de página a partir de la cual se requieren los resultados. La primera página empieza desde 0. Por defecto, el valor es 0|No
size|entero|Indica el número de elementos a obtener. Por defecto, el valor es 10|No
order|string|Indica la propiedad por la que se ordena y el orden, separados por coma. Ejemplo: name,asc |No

##### Ejemplo Petición

Queremos obtener las empresas pertenecientes a la red de la empresa con CIF B15076086 y filtrar entre aquellas cuyo CIF sea X15076086

GET
https://app.dokify.net/app/company/network?company[]=:B15076086&q=X15076086&page=0&size=10&sort=name,asc


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "links": [
        {
            "rel": "first",
            "href": "https://app.dokify.net/app/company/network?company[]=:B15076086&q=X15076086&page=0&size=10&sort=name,asc"
        },
        {
            "rel": "self",
            "href": "https://app.dokify.net/app/company/network?company[]=:B15076086&q=X15076086&page=0&size=10&sort=name,asc"
        },
        {
            "rel": "next",
            "href": "https://app.dokify.net/app/company/network?company[]=:B15076086&q=X15076086&page=1&size=10&sort=name,asc"
        },
        {
            "rel": "last",
            "href": "https://app.dokify.net/app/company/network?company[]=:B15076086&q=X15076086&page=3&size=10&sort=name,asc"
        }
    ],
    "network": [
        {
            "activity": null,
            "address": "C/Ancha, 1",
            "agreement": "",
            "alerts": null,
            "business_contact": null,
            "business_group": null,
            "can_access_external_visit": null,
            "can_pay_for_contracts": false,
            "can_suggest": null,
            "capital_stock": null,
            "checkbox": null,
            "client_to_pay": null,
            "commercial": "Leofontaneros",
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
            "cp": "13300",
            "cpv": null,
            "docs": null,
            "env": null,
            "exports": null,
            "files_quota": null,
            "global_id": "586b09c8-b70a-4caa-98ed-666c74ca11ca",
            "has_custom_login": false,
            "has_documents_sync_active": false,
            "has_company_requirement_fields": null,
            "has_employee_requirement_fields": null,
            "has_machine_requirement_fields": null,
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
            "incorporation_date": null,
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
                "is_any_self_employed": false,
                "is_temp_agency": false
            },
            "labels": null,
            "legal_rep": "",
            "license_for_contracts": "0.000",
            "license": null,
            "locale": null,
            "logo": false,
            "manager": null,
            "min_app_version": null,
            "module": null,
            "mutual_insurer_info": null,
            "mutual_insurer": null,
            "name": "Leofontaneros, S.L. (prueba)",
            "network": null,
            "num_clients": null,
            "num_works": null,
            "ok": null,
            "only_network": null,
            "optimized_payment": false,
            "payment_for_application": false,
            "prevention_service": "B45624442",
            "progress": null,
            "read_only": null,
            "referrer_commissions": null,
            "referrer": null,
            "requests": null,
            "route": {
                "name": "company",
                "params": {
                    "company": 100310
                }
            },
            "shortname": "Leofontaneros",
            "scope_of_action": null,
            "state": {
                "uid": 13,
                "name": "Ciudad Real"
            },
            "town": {
                "uid": 0,
                "name": false
            },
            "type": "company",
            "uid": 100310,
            "upload_limit": null,
            "uuid": "company-100310",
            "validation_config": null,
            "vat": "R8591004J",
            "visible": null,
            "company_homologation_without_documents": null,
            "european_vat_question": null,
            "has_shared_requirements": null,
            "is_homologation_procurement": false,
            "has_homologation_private_network": false
        },
        ...
    ],
    "page": {
        "size": 10,
        "totalElements": 40,
        "totalPages": 4,
        "number": 0
    }
}
````

##### Ejemplo Respuesta con Éxito sin resultados

HTTP code: `200`

````
{
    "links": [
        {
            "rel": "first",
            "href": "https://app.dokify.net/app/company/network?company[]=:B15076086&q=X15076086&page=0&size=10&sort=name,asc"
        }
    ],
    "network": [],
    "page": {
        "size": 10,
        "totalElements": 0,
        "totalPages": 0,
        "number": 0
    }
}
````

##### Respuesta Not Found

Cuando no se encuentra la empresa indicada en el parámetro de la ruta company de la petición

HTTP code: `404`


##### Respuesta Prohibido

HTTP code: `403`

-------------------

### Obtener información de un empleado - `GET /app/employee/id/:id?client[]=:cif1&client[]=:cif2`

Obtener la información de un empleado mediante su identificador único especificando el cliente o grupo de clientes para los que trabaja.

##### Autenticación
Requiere autenticación OAuth Client Credentials Grant Type

##### URL

https://app.dokify.net/app/employee/id/:id?client[]=:cif1&client[]=:cif2

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
id|int|Identificador único del empleado|Sí
client|array|CIFs de los clientes. Sólo se mostrará el empleado si se le ha dado visibilidad para dichos clientes|Sí

##### Ejemplo Petición

Queremos obtener la información del empleado con uid: 848282 que trabaje para el cliente con CIF B15076086.

GET
https://app.dokify.net/app/employees/1016934?client[]=A33742776


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "address": null,
    "alerts": null,
    "birth": null,
    "can_suggest": null,
    "checkbox": null,
    "checkin": null,
    "companies": [
        {
            "activity": null,
            "address": "C/ FRAILE 20",
            "agreement": "Ingenieria y oficinas de estudios técnicos",
            "alerts": null,
            "business_contact": null,
            "business_group": null,
            "can_access_external_visit": null,
            "can_pay_for_contracts": false,
            "can_suggest": null,
            "capital_stock": 3001,
            "checkbox": null,
            "client_to_pay": null,
            "commercial": "CONSTRUCCIONES ARCHY SL",
            "company_homologation_enabled": null,
            "completed": null,
            "connection": null,
            "contact": null,
            "contract_homologation_enabled": true,
            "contracts": null,
            "is_coordinator": null,
            "coordinator_access": null,
            "corporation": {
                "uid": null
            },
            "country": null,
            "cp": "28020",
            "cpv": null,
            "docs": null,
            "env": null,
            "exports": null,
            "files_quota": null,
            "global_id": "2340dd85-8676-4c32-8d17-27c8dc14c19c",
            "has_custom_login": false,
            "has_documents_sync_active": false,
            "has_company_requirement_fields": null,
            "has_employee_requirement_fields": null,
            "has_machine_requirement_fields": null,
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
                "date": "2024-01-22 13:54:15.000000",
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
            "is_manager": true,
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
                "is_any_self_employed": false,
                "is_temp_agency": false
            },
            "labels": null,
            "legal_rep": "",
            "license_for_contracts": "0.000",
            "license": null,
            "locale": null,
            "logo": "https://storage.googleapis.com/dokify-public/39d8907c-9ab8-43a5-b646-24e33227b988.jpg",
            "manager": null,
            "min_app_version": null,
            "module": null,
            "mutual_insurer_info": null,
            "mutual_insurer": 1,
            "name": "CLIENTE - Dokify Demo",
            "network": null,
            "num_clients": null,
            "has_works": null,
            "num_works": null,
            "ok": null,
            "only_network": null,
            "optimized_payment": true,
            "payment_for_application": true,
            "prevention_service": "B64076482",
            "progress": null,
            "read_only": null,
            "referrer_commissions": null,
            "referrer": null,
            "requests": null,
            "route": {
                "name": "company",
                "params": {
                    "company": 5
                }
            },
            "shortname": "CLIENTE - Dokify Demo",
            "scope_of_action": null,
            "state": {
                "uid": 28,
                "name": "Madrid"
            },
            "town": {
                "uid": 0,
                "name": false
            },
            "type": "company",
            "uid": 5,
            "upload_limit": null,
            "uuid": "company-5",
            "validation_config": null,
            "vat": "50546166D",
            "visible": null,
            "company_homologation_without_documents": null,
            "european_vat_question": null,
            "has_shared_requirements": null,
            "is_homologation_procurement": true,
            "has_homologation_private_network": false,
            "employee": null
        }
    ],
    "completed": null,
    "connection": null,
    "contact": null,
    "country": {
        "uid": 105,
        "code": "408",
        "name": "Corea del Norte (Rep. Democ.)",
        "language": "en",
        "charCode": "KP"
    },
    "current_workplace": null,
    "docs": null,
    "email": "",
    "firstname": "5555",
    "gender": null,
    "has_pending_assignments": null,
    "in_trash": null,
    "instanceof": null,
    "is_login": null,
    "is_own": null,
    "is_preventive_resource": null,
    "kind": null,
    "location": null,
    "logo": null,
    "logo_url": null,
    "manager": null,
    "mobile": null,
    "module": null,
    "name": "5555 5555",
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
    "surname": "5555",
    "town": null,
    "transferable": null,
    "trash_companies": null,
    "type": null,
    "uid": 1016934,
    "unit": null,
    "uuid": null,
    "vat": "55555333",
    "num_clients": null,
    "timezone": null,
    "tz_offset": null,
    "locale": null,
    "ua": null
}
````

##### Respuesta Not Found

Cuando no se encuentra ningún empleado que trabaje para el cliente o grupo de clientes especificado.

HTTP code: `404`

##### Respuesta Prohibido

HTTP code: `403`