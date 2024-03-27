| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Empleados de una empresa](#obtener-empleados-de-una-empresa---get-appcompanyvatemployees)| GET | `/app/company/:vat/employees`
| [Network de una empresa](#obtener-la-red-de-contrataci%C3%B3n-de-una-empresa---get-appcompanyvatnetwork) | GET | `/app/company/:vat/network`

-------------------

### Obtener empleados de una empresa - `GET /app/company/:vat/employees`

Obtener los empleados de una empresa pudiendo filtrar la búsqueda por nombre, apellidos o DNI del mismo.

##### Autenticación
Requiere autenticación OAuth Client Credentials Grant Type

##### URL

https://app.dokify.net/app/company/:vat/employees

##### Parámetros de ruta

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|CIF de la empresa

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
q|string|filtra la búsqueda por nombre, apellidos o DNI del empleado|No


##### Parámetros de paginación

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
page|entero|Indica el número de página a partir de la cual se requieren los resultados. La primera página empieza desde 0. Por defecto, el valor es 0|No
size|entero|Indica el número de elementos a obtener. Por defecto, el valor es 10|No
order|string|Indica la propiedad por la que se ordena y el orden, separados por coma. Los campos contemplados para ordenar son uid, firstname, surname,name, vat. Ejemplo: name,asc. Por defecto se ordenan por firstname |No

##### Ejemplo Petición

Queremos obtener los empleados de la empresa con CIF B15076086 y filtrar entre aquellos que se llamen Juan

GET
https://app.dokify.net/app/company/B15076086/employees?q=Juan&page=0&size=10&sort=name,asc


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "links": [
        {
            "rel": "first",
            "href": "https://app.dokify.net/app/company/B15076086/employees?page=0&size=10&sort=name,asc"
        },
        {
            "rel": "self",
            "href": "https://app.dokify.net/app/company/B15076086/employees?page=0&size=10&sort=name,asc"
        },
        {
            "rel": "next",
            "href": "https://app.dokify.net/app/company/B15076086/employees?page=1&size=10&sort=name,asc"
        },
        {
            "rel": "last",
            "href": "https://app.dokify.net/app/company/B15076086/employees?page=3&size=10&sort=name,asc"
        }
    ],
    "employees": [
        {
            "country": {
                "uid": 174,
                "code": "724",
                "name": "España",
                "language": "es",
                "charCode": "ES"
            },
            "email": "juanperezsanchez@domain.com",
            "firstname": "Juan",
            "name": "Juan Pérez Sánchez",
            "surname": "Pérez Sánchez",
            "uid": 1083425,
            "vat": "12345678A"
        },
        {
            "country": {
                "uid": 174,
                "code": "724",
                "name": "España",
                "language": "es",
                "charCode": "ES"
            },
            "email": "juanrodriguezlopez@domain.com",
            "firstname": "Juan",
            "name": "Juan Rodríguez López",
            "surname": "Rodríguez López",
            "uid": 848502,
            "vat": "12345678B"
        }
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
            "href": "https://app.dokify.net/app/company/B15076086/employees?page=0&size=10&sort=name,asc"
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

Cuando no se encuentra la empresa indicada en el parámetro de la ruta vat de la petición

HTTP code: `404`

##### Respuesta Prohibido

HTTP code: `403`


-------------------

### Obtener la red de contratación de una empresa - `GET /app/company/:vat/network`

Obtener la red de contratación de una empresa pudiendo filtrar la búsqueda por nombre o CIF de una empresa perteneciente a la red.

##### Autenticación
Requiere autenticación OAuth Client Credentials Grant Type

##### URL

https://app.dokify.net/app/company/:vat/network

##### Parámetros de ruta

Nombre  | Tipo | Descripción
------- | ---- | -----------
vat|string|CIF de la empresa

##### Parámetros de consulta

Nombre  | Tipo | Descripción | Requerido |
------- | ---- | ----------- | --------- |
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
https://app.dokify.net/app/company/B15076086/network?q=X15076086&page=0&size=10&sort=name,asc


##### Ejemplo Respuesta con Éxito

HTTP code: `200`

````
{
    "links": [
        {
            "rel": "first",
            "href": "https://app.dokify.net/app/company/B15076086/network?q=X15076086&page=0&size=10&sort=name,asc"
        },
        {
            "rel": "self",
            "href": "https://app.dokify.net/app/company/B15076086/network?q=X15076086&page=0&size=10&sort=name,asc"
        },
        {
            "rel": "next",
            "href": "https://app.dokify.net/app/company/B15076086/network?q=X15076086&page=1&size=10&sort=name,asc"
        },
        {
            "rel": "last",
            "href": "https://app.dokify.net/app/company/B15076086/network?q=X15076086&page=3&size=10&sort=name,asc"
        }
    ],
    "network": [
        [
            {
                "name": "CLIENTE - Dokify Demo",
                "uid": "238631",
                "vat": "X15076086"
            }
        ]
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
            "href": "https://app.dokify.net/app/company/B15076086/network?q=X15076086&page=0&size=10&sort=name,asc"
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

Cuando no se encuentra la empresa indicada en el parámetro de la ruta vat de la petición

HTTP code: `404`


##### Respuesta Prohibido

HTTP code: `403`
