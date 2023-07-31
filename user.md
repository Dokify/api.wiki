| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear usuario](#-dar-de-alta-usuario---post-appuser) | POST | `/user` 
| [Asignar Grupos](#asignar-grupos---post-appuseruidassigngroupsgroupgroupid1groupgroupid2) | POST | `/user/:uid/assign/groups?group[]=:groupId1&group[]=:groupId2`
| [Desasignar Grupos](#desasignar-grupos---delete-appuseruidassigngroupsgroupgroupid1groupgroupid2) | POST | `/user/:uid/assign/groups?group[]=:groupId1&group[]=:groupId2`

-------------------

<h3 id="crearusuario"> Dar de alta usuario - `POST /app/user`</h3>

Dar de alta un usuario en una empresa.

##### URL

https://app.dokify.net/app/user

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
name|string|Nombre del usuario
surname|string|Apellido del usuario.
username|string|Nombre único de usuario.
email|string|Email del usuario.
vat|string|(opcional) NIF del usuario .
phone|string|(opcional) Teléfono del usuario.
address|string|(opcional) Dirección postal del usuario.
ignore_identity_provider|int|(opcional) Valor "1" si queremos que el usuario no tenga obligación de acceder a dokify a través del sistema de identificación de su empresa.
lock_location|int|(opcional) Valor "1" si queremos que la geolocalización del usuario no se actualice a tiempo real y se mantenga la asociada a su dirección postal.
security|int|(opcional) Valor "1" si el usuario será responsable del control de accesos.
homologation|int|(opcional) Valor "1" si el usuario tendrá habilitado el módulo de homologación.

#### Ejemplo Petición

Queremos invitar a un empleado con los siguientes datos:

- firstname: Pepe
- surname: Pérez
- vat: 123457890123
- country: 008
- email: prob2an345do12@correo.es

POST
https://app.dokify.net/app/employee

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


### Asignar Grupos - POST `/app/user/:uid/assign/groups?group[]=:groupId1&group[]=:groupId2`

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
      "name": "GETAFE",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 79775,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "10",
      "requests_rejected": "1",
      "requests_expired": "67",
      "requests_validated": "91",
      "requests_pending": "116",
      "docs_status_updated_at": {
        "date": "2021-08-06 09:00:57.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false,
      "in_progress": true
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "Centros",
      "route": null,
      "type": null,
      "uid": 3248,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null,
      "notification": null,
      "global_id": null
    },
    "starting_date": null,
    "type": null,
    "uid": 734412230,
    "has_all_documents_valid": null
}
```

##### URL

https://app.dokify.net/app/user/:uid/assign/groups?group[]=:groupId1&group[]=:groupId2

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
uid|string|UID del usuario al que queremos asignar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos asignar el grupo con id `79775` al usuario con id `86259`

POST
https://app.dokify.net/app/user/86259/assign/groups?group[]=79775

##### Ejemplo Respuesta

HTTP code: `200`

```json
[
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
      "has_shared_requirements": null,
      "instanceof": null,
      "is_own": null,
      "kind": null,
      "login_is_coordinator": null,
      "module": null,
      "name": "GETAFE",
      "num_companies": null,
      "num_employees": null,
      "num_machines": null,
      "organization": null,
      "route": null,
      "type": "group",
      "uid": 79775,
      "uuid": null,
      "can_edit_address": false,
      "can_edit_duration": false,
      "start_date": null,
      "end_date": null,
      "about_expire_email_date": null,
      "expired_email_date": null,
      "completed_percentage": 0,
      "address": "",
      "requests_attached": "10",
      "requests_rejected": "1",
      "requests_expired": "67",
      "requests_validated": "91",
      "requests_pending": "116",
      "docs_status_updated_at": {
        "date": "2021-08-06 09:00:57.000000",
        "timezone_type": 3,
        "timezone": "UTC"
      },
      "is_relevant": false,
      "in_progress": true
    },
    "is_bounce": null,
    "locked": null,
    "organization": {
      "category": null,
      "company": null,
      "instanceof": null,
      "name": "Centros",
      "route": null,
      "type": null,
      "uid": 3248,
      "hierarchy": null,
      "mandatory": null,
      "readonly": null,
      "has_client_relation": null,
      "notification": null,
      "global_id": null
    },
    "starting_date": null,
    "type": null,
    "uid": 734412230,
    "has_all_documents_valid": null
  }
]
```

----

### Desasignar Grupos - Delete `/app/user/:uid/assign/groups?group[]=:groupId1&group[]=:groupId2`

Elimina las asignaciones de esos grupos para el usuario indicado.

##### URL

https://app.dokify.net/app/user/:uid/assign/groups?group[]=:groupId1&group[]=:groupId2

##### Parámetros

Nombre  | Tipo | Descripción
------- | ---- | -----------
uid|string|UID del usuario al que queremos asignar los grupos
group|array|Ids de los grupos que queremos asignar

##### Ejemplo Petición

Queremos desasignar el grupo con id `79775` al usuario con id `86259`

DELETE
https://app.dokify.net/app/user/86259/assign/groups?group[]=79775

##### Ejemplo Respuesta

HTTP code: `204`

---