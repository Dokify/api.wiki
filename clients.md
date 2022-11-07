| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Listado de clientes](#-listado-de-clientes---get-appclientslist) | GET | `/app/clients/list`

-------------------

<h3 id="crearinvitacion"> Listado de clientes - `GET /app/clients/list`</h3>

Petición que devuelve una colección de clientes.

##### URL

https://app.dokify.net/app/clients/list

#### Ejemplo Petición

GET
https://app.dokify.net/app/clients/list

##### Ejemplo Respuesta

HTTP code: `200`

```json
[
    {
        "address": "Aguacate",
        "commercial": "Mantenimiento Carlos",
        "corporation": {
            "uid": null
        },
        "cp": "28047",
        "global_id": "427bb691-8af2-4dde-a5e7-67c4f7e104ae",
        "instanceof": "empresa",
        "is_self_controlled": true,
        "kind": {
            "0": "company",
            "1": "requestable",
            "kind": 0,
            "is_company": true,
            "is_self_employed": false,
            "is_temp_agency": false
        },
        "license_for_contracts": "0.000",
        "logo": "https:\/\/storage.googleapis.com\/dokify-public\/7e0ec2df-1d5f-4cc5-a13b-e84becefced9.jpg",
        "mutual_insurer": 1,
        "name": "Mantenimiento Carlos",
        "route": {
            "name": "company",
            "params": {
                "company": 116690
            }
        },
        "shortname": "Mantenimiento Carlos",
        "state": {
            "uid": 28,
            "name": "Madrid"
        },
        "town": {
            "uid": 4356,
            "name": "Madrid"
        },
        "type": "company",
        "uid": 116690,
        "uuid": "company-116690",
        "vat": "D4506361G"
    }
]
````