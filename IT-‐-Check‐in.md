IT -> Cada registro de acceso de empleado a un centro de trabajo lo guardamos como un checkin.

| Descripción | Método | Ruta |
| ---------------------- |--------------------|-----|
| [Elencare checkins](#elencare-checkins---get-checkin) | GET | `/checkin`
| [Creare checkin](#creare-checkin--post-checkin) | POST | `/checkin`
| [Creare checkin](#creare-checkin--post-qrid) | POST | `/qr/:id`
| [Recuperare un checkin](#recuperar-un-checkin---get-checkinid) | GET | `/checkin/:id`

### Risorsa

Il check-in è rappresentato da un oggetto "JSON". La variabile status rappresenta lo stato in cui si trova il check-in. [Vedi altro](https://github.com/Dokify/api/wiki/Checkin-Status)

Esempio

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

### Elencare checkins - `GET /checkin`

Restituisce il numero di check-in effettuati nei centri di lavoro dell'utente collegato.

##### URL

https://app.dokify.net/app/checkin

##### Parametri

Nome  | Tipo | Descrizione
------- | ---- | -----------
count  | string | 'total' 'wrongs' 'valids' - Indica se vogliamo ottenere il numero di check-in validi, non validi o totali
intervallo  | [interval_spec](http://php.net/manual/es/dateinterval.construct.php) | Intervallo di tempo che vogliamo che teniate in considerazione per ottenere i checkin.

##### Esempio Petizione

Vogliamo ottenere il numero totale di check-in in un giorno.

`count=total`
`interval=P1D`

GET
https://app.dokify.net/app/checkin?interval=P1D&count=total

##### Esempio Risposta

HTTP code: `200`

````
23
````

-----------

### Creare checkin -`POST /checkin`

Effettuare il check-in per un dipendente appartenente ad una specifica azienda. Il check-in verrà registrato associato all'utente collegato all'API.

##### URL

https://app.dokify.net/app/checkin

##### Parámetros

Nome  | Tipo | Descrizione
------- | ---- | -----------
employee  | string | CF del dipendente di cui vogliamo registrare l'accesso.
company  | string | P.IVA dell’azienda per la quale lavora il dipendente.

##### Risposta

Formato: `JSON`

HTTP code: `201`

Header: `Location: /app/checkin/:id`

L'oggetto JSON restituito rappresenta il check-in registrato, vedere [Risorsa.] (#risorsa)

**Errori**

È possibile ottenere il codice HTTP: risposta `403` con i seguenti presupposti:

- L'azienda non è registrata su dokify

- Il dipendente non è registrato in dokify

- Il dipendente non appartiene all'azienda indicata

##### Esempio Petizione

POST
https://app.dokify.net/app/checkin?company=50546166D&employee=79777848W

##### Esempio Risposta

HTTP code: `201`

Header: `Location: /app/checkin/861713`

Oggetto JSON risorsa check-in vedere [Risorsa.] (#risorsa)

-----------------------

### Creare checkin -`POST /qr/:id`

Effettua il check-in per un dipendente utilizzando la QR card generata da dokify. Il dipendente deve avere tutti i documenti validi per tutte le aziende per cui lavora.
Trascorsi 3 minuti, la richiesta successiva registrerà il check-out del dipendente.

##### URL

https://app.dokify.net/app/qr/:id

##### Parametri

Nome  | Tipo | Descrizione
------- | ---- | -----------
id  | string | Id del dipendente. Il percorso ottenuto dalla QR card generata da dokify

##### Risposta

Formato: `JSON`

HTTP code: `201`

Header: `Location: /app/checkin/:id`

L'oggetto JSON restituito rappresenta il check-in registrato, vedere [Risorsa.] (#risorsa)

**Errori**

E' possibile ottenere una risposta HTTP code: `403` con i siguenti presupposti:

- L'azienda non è registrata su dokify

- Il dipendente non è registrato in dokify

- Il dipendente non appartiene all'azienda indicata

##### Esempio Petizioni

POST
https://app.dokify.net/app/qr/678136

##### Esempio Risposta

HTTP code: `201`

Header: `Location: /app/checkin/861713`

Oggetto JSON risorsa checkin, vedere [Risorsa.] (#risorsa)

-----------------------

### Recuperare un checkin - `GET /checkin/:id`

Restituisce la risorsa "checkin" desiderata.

##### URL

https://app.dokify.net/app/checkin/:id

##### Parametri

_none_

##### Risposta

Formato: `JSON`

HTTP code: `200`

Oggetto JSON risorsa checkin, vedere [Risorsa.] (#risorsa)

##### Esempio Petizione

GET
https://app.dokify.net/app/checkin/861713

##### Esempio Risposta

HTTP code: `200`

Oggetto JSON risorsa checkin, vedere [Risorsa.] (#risorsa)