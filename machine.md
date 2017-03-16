Cada registro de acceso de empleado a un centro de trabajo lo guardamos como un checkin.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listar máquinas](#listar-máuinas---get-checkin) | GET | `/machine/offline`

### Recurso

El listado de máquinas está representado por un objeto `JSON`.

Ejemplo

````json
{
  "uid": 861713,
  "type": "checkin",
  "checkin_profile": 78981,
  "checkin_date": 1437651270,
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
    "docs": null,
    "email": null,
    "firstname": null,
    "gender": null,
    "in_trash": null,
    "instanceof": null,
    "is_login": null,
    "is_own": null,
    "kind": null,
    "location": null,
    "logo": null,
    "manager": null,
    "mobile": null,
    "module": null,
    "name": "Fulanito Pérez",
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
    "surname": null,
    "town": null,
    "transferable": null,
    "trash_companies": null,
    "type": null,
    "uid": 694161,
    "unit": null,
    "uuid": null,
    "vat": "79777848W"
  },
  "company": {
    "activity": null,
    "address": null,
    "agreement": null,
    "alerts": null,
    "checkbox": null,
    "commercial": null,
    "completed": null,
    "connection": null,
    "contact": null,
    "contracts": null,
    "country": null,
    "cp": null,
    "env": null,
    "exports": null,
    "has_transfer_pending": null,
    "in_trash": null,
    "instanceof": null,
    "invoices_count": null,
    "is_client": null,
    "is_contract": null,
    "is_corporation": null,
    "is_direct_client": null,
    "is_login": null,
    "is_own": null,
    "kind": null,
    "labels": null,
    "legal_rep": null,
    "license": null,
    "locale": null,
    "logo": null,
    "min_app_version": null,
    "module": null,
    "name": "Dokify Demo",
    "network": null,
    "ok": null,
    "progress": null,
    "read_only": null,
    "requests": null,
    "shortname": null,
    "state": null,
    "town": null,
    "type": null,
    "uid": 5,
    "uuid": null,
    "validation_config": null,
    "vat": "50546166D",
    "visible": null,
    "num_works": null
  },
  "checkout_profile": null,
  "checkout_date": null,
  "machine": null,
  "completed": false,
  "user_address": "",
  "owner": {
    "activity": null,
    "address": null,
    "agreement": null,
    "alerts": null,
    "checkbox": null,
    "commercial": null,
    "completed": null,
    "connection": null,
    "contact": null,
    "contracts": null,
    "country": null,
    "cp": null,
    "env": null,
    "exports": null,
    "has_transfer_pending": null,
    "in_trash": null,
    "instanceof": null,
    "invoices_count": null,
    "is_client": null,
    "is_contract": null,
    "is_corporation": null,
    "is_direct_client": null,
    "is_login": null,
    "is_own": null,
    "kind": null,
    "labels": null,
    "legal_rep": null,
    "license": null,
    "locale": null,
    "logo": null,
    "min_app_version": null,
    "module": null,
    "name": "Dokify Demo",
    "network": null,
    "ok": null,
    "progress": null,
    "read_only": null,
    "requests": null,
    "shortname": null,
    "state": null,
    "town": null,
    "type": null,
    "uid": 5,
    "uuid": null,
    "validation_config": null,
    "vat": "50546166D",
    "visible": null,
    "num_works": null
  },
  "user": {
    "uid": 55261,
    "username": "pdelmoral",
    "name": "Pablo ",
    "surname": "del Moral",
    "email": "pdelmoral@dokify.net",
    "address": ""
  },
  "location": [],
  "user_checkout": [],
  "duration": null,
  "status": 2
}
````

-------------------

### Listar máquinas - `GET /machine/offline`

Devuelve un listado de las máquinas y los datos más relevantes de cada máquina. 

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

````

