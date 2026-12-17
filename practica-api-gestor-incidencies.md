# Pràctica: API REST de gestió d'incidències informàtiques

## 1. Objectiu

Una empresa necessita una API per registrar incidències informàtiques, consultar-ne l'estat i gestionar els tècnics que les resolen.

Desenvolupa una API amb Python i Flask seguint l'especificació següent. Hauràs d'implementar les classes, les operacions sobre les dades i els 10 endpoints indicats.

- Les dades s'han d'emmagatzemar en memòria durant l'execució del servidor.
- Totes les peticions amb cos i les respostes han d'utilitzar el format JSON.
- No cal desenvolupar un client, una interfície gràfica, un sistema d'autenticació ni utilitzar una base de dades.
- En reiniciar el servidor es recuperaran les dades inicials.

## 2. Model de dades

Implementa les classes següents respectant els noms dels atributs i els tipus de dades especificats.

### Classe `Incidencia`

| Atribut | Tipus Python | Descripció |
| --- | --- | --- |
| `id` | `int` | Identificador únic de la incidència. |
| `titol` | `str` | Títol de la incidència. |
| `descripcio` | `str` | Descripció del problema. |
| `sollicitant` | `str` | Nom de la persona que comunica la incidència. |
| `prioritat` | `str` | Prioritat: `baixa`, `mitjana`, `alta` o `critica`. |
| `estat` | `str` | Estat: `oberta`, `en_progres`, `resolta` o `tancada`. |
| `data_creacio` | `str` | Data de creació en format YYYY-MM-DD. |
| `tecnic_id` | `int \| None` | Identificador del tècnic assignat o `None` si no en té cap. |
| `resolucio` | `str \| None` | Descripció de la solució o `None` si encara no s'ha indicat. |

### Classe `Tecnic`

| Atribut | Tipus Python | Descripció |
| --- | --- | --- |
| `id` | `int` | Identificador únic del tècnic. |
| `nom` | `str` | Nom i cognoms. |
| `email` | `str` | Correu electrònic. |
| `especialitat` | `str` | Especialitat: `hardware`, `software`, `xarxes` o `seguretat`. |
| `actiu` | `bool` | Indica si el tècnic està actiu. |

Un tècnic pot tenir diverses incidències assignades. Cada incidència pot estar assignada a un únic tècnic o no tenir-ne cap.

Les dades inicials s'han de transformar en instàncies de les classes corresponents i mantenir-se en memòria.

## 3. Especificació dels endpoints

| Núm. | Mètode | Ruta | Funcionalitat |
| --- | --- | --- | --- |
| 1 | GET | `/incidencies` | Consultar totes les incidències i filtrar-les. |
| 2 | GET | `/incidencies/<id>` | Consultar una incidència per identificador. |
| 3 | POST | `/incidencies` | Crear una incidència. |
| 4 | PUT | `/incidencies/<id>` | Actualitzar una incidència. |
| 5 | GET | `/tecnics` | Consultar tots els tècnics. |
| 6 | GET | `/tecnics/<id>` | Consultar un tècnic per identificador. |
| 7 | POST | `/tecnics` | Crear un tècnic. |
| 8 | PUT | `/tecnics/<id>` | Actualitzar un tècnic. |
| 9 | GET | `/tecnics/<id>/incidencies` | Consultar les incidències assignades a un tècnic. |
| 10 | PUT | `/incidencies/<id>/assignacio` | Assignar o desassignar un tècnic. |

### 1. GET /incidencies

Retorna una llista JSON amb totes les incidències i tots els seus atributs.

Admet dos paràmetres de consulta opcionals: `estat` i `prioritat`.

Exemples:

- `/incidencies`
- `/incidencies?estat=oberta`
- `/incidencies?prioritat=alta`
- `/incidencies?estat=oberta&prioritat=alta`

Si es proporcionen tots dos paràmetres, les incidències han de complir totes dues condicions. Si no hi ha coincidències, es retorna una llista buida.

### 2. GET /incidencies/<id>

Retorna la incidència corresponent a l'identificador indicat.

Exemple: `/incidencies/1`

Resposta:

```json
{
  "id": 1,
  "titol": "Ordinador no arrenca",
  "descripcio": "L'ordinador no respon en prémer el botó d'encesa.",
  "sollicitant": "Anna Garcia",
  "prioritat": "alta",
  "estat": "oberta",
  "data_creacio": "2026-12-10",
  "tecnic_id": null,
  "resolucio": null
}
```

Si no existeix, retorna un error 404.

### 3. POST /incidencies

Crea una incidència a partir del cos JSON següent:

```json
{
  "titol": "Impressora sense connexió",
  "descripcio": "No es poden enviar documents a la impressora.",
  "sollicitant": "Marc Puig",
  "prioritat": "mitjana"
}
```

L'identificador es genera automàticament. L'estat inicial és `oberta`, la data de creació és la data actual del servidor, i els camps `tecnic_id` i `resolucio` tenen el valor `null`.

Retorna la incidència creada completa amb el codi 201.

### 4. PUT /incidencies/<id>

Actualitza els camps modificables d'una incidència existent. El cos JSON ha de contenir:

```json
{
  "titol": "Ordinador no arrenca",
  "descripcio": "S'ha detectat un problema amb la font d'alimentació.",
  "sollicitant": "Anna Garcia",
  "prioritat": "alta",
  "estat": "resolta",
  "resolucio": "S'ha substituït la font d'alimentació."
}
```

L'identificador, la data de creació i el tècnic assignat no es modifiquen amb aquest endpoint. El camp `resolucio` admet el valor `null`.

Retorna la incidència actualitzada completa. Si no existeix, retorna un error 404.

### 5. GET /tecnics

Retorna una llista JSON amb tots els tècnics i tots els seus atributs.

### 6. GET /tecnics/<id>

Retorna el tècnic corresponent a l'identificador indicat.

Exemple: `/tecnics/1`

Resposta:

```json
{
  "id": 1,
  "nom": "Jordi Soler",
  "email": "jordi.soler@example.com",
  "especialitat": "hardware",
  "actiu": true
}
```

Si no existeix, retorna un error 404.

### 7. POST /tecnics

Crea un tècnic a partir del cos JSON següent:

```json
{
  "nom": "Pau Serra",
  "email": "pau.serra@example.com",
  "especialitat": "xarxes",
  "actiu": true
}
```

L'identificador es genera automàticament.

Retorna el tècnic creat complet amb el codi 201.

### 8. PUT /tecnics/<id>

Actualitza les dades d'un tècnic existent. El cos JSON ha de contenir:

```json
{
  "nom": "Jordi Soler",
  "email": "jordi.soler@example.com",
  "especialitat": "hardware",
  "actiu": false
}
```

L'identificador no es modifica. Retorna el tècnic actualitzat complet. Si no existeix, retorna un error 404.

### 9. GET /tecnics/<id>/incidencies

Retorna una llista JSON amb les incidències que tenen assignat el tècnic indicat.

Exemple: `/tecnics/2/incidencies`

Si el tècnic existeix però no té cap incidència assignada, retorna una llista buida. Si el tècnic no existeix, retorna un error 404.

### 10. PUT /incidencies/<id>/assignacio

Modifica el tècnic assignat a una incidència existent.

Exemple de petició a `/incidencies/1/assignacio`:

```json
{
  "tecnic_id": 1
}
```

Per desassignar el tècnic, es proporciona el valor `null`:

```json
{
  "tecnic_id": null
}
```

El tècnic indicat ha d'existir i estar actiu. La resta de camps de la incidència no es modifiquen.

Retorna la incidència actualitzada completa. Si no existeix la incidència o el tècnic indicat, retorna un error 404. Si el tècnic està inactiu, retorna un error 400.

## 4. Validacions i codis de resposta

- Els identificadors han de ser únics dins de cada tipus de recurs i no els ha de proporcionar el client.
- En les peticions POST i PUT són obligatoris tots els camps indicats al cos de la petició. Cal respectar els tipus de dades i els valors permesos.
- Els camps no previstos a l'especificació de la petició no s'han d'utilitzar per modificar les dades.
- Qualsevol valor d'estat permès es pot assignar directament, sense implementar un flux de transicions.
- El codi de resposta ha de correspondre al resultat de l'operació.

| Codi HTTP | Quan s'ha d'utilitzar |
| --- | --- |
| 200 OK | Consulta o actualització correcta. |
| 201 Created | Creació correcta d'un recurs. |
| 400 Bad Request | Dades incorrectes, camps obligatoris absents o valors no permesos. |
| 404 Not Found | El recurs sol·licitat no existeix. |

Les respostes d'error han de seguir aquest format JSON:

```json
{
  "error": "La incidència indicada no existeix."
}
```

## 5. Dades inicials

Pots copiar i enganxar aquestes variables de Python per començar a desenvolupar l'aplicació.

Les llistes contenen diccionaris amb les dades inicials. Utilitza-les per inicialitzar les col·leccions d'objectes de les classes desenvolupades. Recorda que en Python `None`, `True` i `False` corresponen a `null`, `true` i `false` en JSON.

```python
tecnics_inicials = [
    {
        "id": 1,
        "nom": "Jordi Soler",
        "email": "jordi.soler@example.com",
        "especialitat": "hardware",
        "actiu": True
    },
    {
        "id": 2,
        "nom": "Marta Roca",
        "email": "marta.roca@example.com",
        "especialitat": "xarxes",
        "actiu": True
    },
    {
        "id": 3,
        "nom": "David Ferrer",
        "email": "david.ferrer@example.com",
        "especialitat": "software",
        "actiu": True
    },
    {
        "id": 4,
        "nom": "Laia Vidal",
        "email": "laia.vidal@example.com",
        "especialitat": "seguretat",
        "actiu": False
    },
    {
        "id": 5,
        "nom": "Nuria Costa",
        "email": "nuria.costa@example.com",
        "especialitat": "software",
        "actiu": True
    }
]

incidencies_inicials = [
    {
        "id": 1,
        "titol": "Ordinador no arrenca",
        "descripcio": "L'ordinador no respon en prémer el botó d'encesa.",
        "sollicitant": "Anna Garcia",
        "prioritat": "alta",
        "estat": "oberta",
        "data_creacio": "2026-12-10",
        "tecnic_id": None,
        "resolucio": None
    },
    {
        "id": 2,
        "titol": "Sense connexió a Internet",
        "descripcio": "L'ordinador no té accés a la xarxa.",
        "sollicitant": "Marc Puig",
        "prioritat": "alta",
        "estat": "en_progres",
        "data_creacio": "2026-12-10",
        "tecnic_id": 2,
        "resolucio": None
    },
    {
        "id": 3,
        "titol": "Error en iniciar sessió",
        "descripcio": "L'usuari no pot accedir al seu compte.",
        "sollicitant": "Laura Mas",
        "prioritat": "mitjana",
        "estat": "resolta",
        "data_creacio": "2026-12-11",
        "tecnic_id": 3,
        "resolucio": "S'ha restablert la contrasenya."
    },
    {
        "id": 4,
        "titol": "Impressora bloquejada",
        "descripcio": "Els documents queden a la cua d'impressió.",
        "sollicitant": "Pere Serra",
        "prioritat": "baixa",
        "estat": "oberta",
        "data_creacio": "2026-12-11",
        "tecnic_id": None,
        "resolucio": None
    },
    {
        "id": 5,
        "titol": "Servidor inaccessible",
        "descripcio": "No es pot accedir al servidor de fitxers.",
        "sollicitant": "Clara Bosch",
        "prioritat": "critica",
        "estat": "en_progres",
        "data_creacio": "2026-12-12",
        "tecnic_id": 2,
        "resolucio": None
    },
    {
        "id": 6,
        "titol": "Pantalla sense imatge",
        "descripcio": "El monitor no mostra cap imatge.",
        "sollicitant": "Pol Vila",
        "prioritat": "mitjana",
        "estat": "tancada",
        "data_creacio": "2026-12-12",
        "tecnic_id": 1,
        "resolucio": "S'ha substituït el cable de vídeo."
    },
    {
        "id": 7,
        "titol": "Aplicació molt lenta",
        "descripcio": "El programa de gestió triga molt a carregar.",
        "sollicitant": "Eva Font",
        "prioritat": "mitjana",
        "estat": "en_progres",
        "data_creacio": "2026-12-13",
        "tecnic_id": 3,
        "resolucio": None
    },
    {
        "id": 8,
        "titol": "Correu sospitós",
        "descripcio": "S'ha rebut un missatge de procedència desconeguda.",
        "sollicitant": "Arnau Prat",
        "prioritat": "alta",
        "estat": "oberta",
        "data_creacio": "2026-12-14",
        "tecnic_id": None,
        "resolucio": None
    },
    {
        "id": 9,
        "titol": "Teclat avariat",
        "descripcio": "Algunes tecles no funcionen.",
        "sollicitant": "Maria Gil",
        "prioritat": "baixa",
        "estat": "resolta",
        "data_creacio": "2026-12-15",
        "tecnic_id": 1,
        "resolucio": "S'ha substituït el teclat."
    },
    {
        "id": 10,
        "titol": "Error en actualitzar el programa",
        "descripcio": "L'actualització de l'aplicació no es completa.",
        "sollicitant": "Quim Pons",
        "prioritat": "mitjana",
        "estat": "oberta",
        "data_creacio": "2026-12-16",
        "tecnic_id": None,
        "resolucio": None
    }
]
```
