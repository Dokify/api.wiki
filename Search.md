Consultas dokify

| Descripción                           | Método | Ruta |
|---------------------------------------|--------|-----|
| [Buscar empleados](#buscar-empleados---get-appsearchglobalemployeevatvat) | GET    | `/app/search/global/employee?vat=:vat`

-----------

### Buscar Empleados - `GET /app/search/global/employee?vat=:vat`

Realizar una búsqueda para encontrar empleados registrados en dokify

##### URL

https://app.dokify.net/app/search/global/employee

##### Parámetros

Nombre  | Tipo    | Longitud Minima |Descripción
------- |---------|-----------------| -----------
vat  | string | 6 carácteres    | Identificación del empleado: Acepta DNI o documento equivalente del país para la verificación de identidad del empleado. 

##### Ejemplo Petición

Queremos buscar el empleado con DNI 123456789A

GET
https://app.dokify.net/app/search/global/employee?vat=123456789A

##### Posibles respuestas

* Uno o más empleados encontrados, devuelve una colección con los empleados

Formato: `JSON`

HTTP code: `200`
````json
[
  {
    "uid": 100,
    "name": "John Doe",
    "firstname": "John",
    "surname": "Doe",
    "vat": "123456789A",
    "email": "123456789A@dokify.net",
    "country": {
      "uid": 174,
      "code": "724",
      "name": "España",
      "language": "es",
      "charCode": "ES"
    }
  }
]
````

* No se encontraron empleados en la búsqueda, devuelve una colección vacia

Formato: `JSON`

HTTP code: `200`
````json
[]
````

* Falta especificar el campo vat o no esta especificado completamente.

Formato: `JSON`

HTTP code: `400`
````json
{
  "error": "The length of the querystring parameter (vat) must be 6 characters or greater."
}
````

### Otros errores

* Acceso no autorizado

Formato: `JSON`

HTTP code: `401`
````json
{
    "error": "..."
}
````
