| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Crear usuario](#crearusuario) | POST | `/user` 
| [Enviar a papelera](#usuariopapelera) | POST | `/user/:email/trash` 
| [Restaurar de papelera](#usuariorestaurar) | POST | `/user/:email/restore` 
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
role|int|(opcional) Identificador del rol que tendrá el usuario en la aplicación (consultar los identificadores disponibles con soporte).

#### Ejemplo Petición

Queremos dar de alta a un usuario con los siguientes datos:

- name: Pepe
- surname: Pérez
- username: PepePer
- email: prob2an345do12@correo.es

POST
https://app.dokify.net/app/user

##### Ejemplo de respuesta si el usuario se crea correctamente

HTTP code: `201`

````json
{
    "message:ok": "Todos los cambios se guardaron correctamente",
    "location": "/app/user/12345678"
}
````

##### Ejemplo de respuesta si el usuario ya existe

HTTP code: `409`

````json
{
    "message:error": "El usuario ya existe"
}
````
-------------------

<h3 id="usuariopapelera"> [Enviar a papelera] - `POST /app/user/prob2an345do12%40correo.es/trash`</h3>

Enviar a un usuario a la papelera de una empresa.

**Nota:** Por favor, asegúrate de codificar el email en la URL utilizando URL encoding. Reemplaza el símbolo "@" por "%40" en el email que desees eliminar. Ejemplo: /app/user/usuario%40example.com/trash

##### URL

https://app.dokify.net/app/user/prob2an345do12%40correo.es/trash

#### Ejemplo Petición

Queremos enviar a la papelera al usuario con email prob2an345do12@correo.es

POST
https://app.dokify.net/app/user/prob2an345do12%40correo.es/trash

##### Ejemplo de respuesta si el usuario se envía a la papelera correctamente

HTTP code: `200`

````json
{
    "location": "/app/user",
    "message:ok": "El usuario ha sido deshabilitado"
}
````

##### Ejemplo de respuesta si el usuario no está en la empresa

HTTP code: `404`

````json
{
    "stop": true,
    "message:error": "Lo sentimos, la página que buscas no existe"
}
````

-------------------

<h3 id="usuariorestaurar"> [Restaurar de papelera] - `POST /app/user/prob2an345do12%40correo.es/restore`</h3>

Restaurar a un usuario de la papelera de una empresa.

**Nota:** Por favor, asegúrate de codificar el email en la URL utilizando URL encoding. Reemplaza el símbolo "@" por "%40" en el email que desees eliminar. Ejemplo: /app/user/usuario%40example.com/restore

##### URL

https://app.dokify.net/app/user/prob2an345do12%40correo.es/restore

#### Ejemplo Petición

Queremos restaurar de la papelera al usuario con email prob2an345do12@correo.es

POST
https://app.dokify.net/app/user/prob2an345do12%40correo.es/restaurar

##### Ejemplo de respuesta si el usuario se restaura de la papelera correctamente

HTTP code: `200`

````json
{
    "reload": true,
    "message:ok": "El usuario ha sido restaurado"
}
````

##### Ejemplo de respuesta si el usuario no está en la empresa

HTTP code: `404`

````json
{
    "stop": true,
    "message:error": "Lo sentimos, la página que buscas no existe"
}
````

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