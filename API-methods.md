All responses are JSON and uses the same format. The only thing that changes is the type of the object in the field results.

| field         | type           | description  |
| ------------- |:-------------:| ----- |
| count      | integer | number of objects found for this query in this page |
| next     | string | url to the next page of the query results |
| previous      | string | url to the previous page of the query results |
| results      | list of objects | List containing all the objects found for the query |

```
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        { ... },
        { ... }
    ]
}
```


# Entities
## Facts
GET /entities

Content-Type: application/json
## Arguments
None
## Response
| field         | type           | description  |
| ------------- |:-------------:| ----- |
| id      | integer | unique identifier for the entity |
| name      | string | name of the entity |
| email      | string | contact email for this entity |
| location      | string | adress where you can find this entity |

```
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "email": "aragonia@gmail.com",
            "name": "Aragonia",
            "location": "Palma"
        }
    ]
}
```

# Animals
## Facts
GET /animals

Content-Type: application/json
## Arguments
None
## Response
| field         | type           | description  |
| ------------- |:-------------:| ----- |
| id      | integer | unique identifier of the animal |
| name      | string | name of the animal |
| breed      | integer | id of the breed of the animal |
| sex      | string | M for male, F for female |
| size      | string | --- |
| weight      | float | weight of the animal in kilograms |
| registration      | string | Dateand time in ISO format when the animal has been added to our system |
| entity      | integer | id of the entity responsible of this animal |
| pic      | image | --- |
| bio      | string | Description of the animal |
| medical_record      | object | object containing medical information of the animal |
|medical_record/vaccines      | string | free text explaining the vaccines the animal has|
|medical_record/castrated      | boolean | True only if the animal is castrated  |
|medical_record/chip      | boolean | True only if the animal has the chip |
|medical_record/comments      | string | Description for other medical information |

```
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "email": "aragonia@gmail.com",
            "name": "Aragonia",
            "location": "Palma"
        }
    ]
}
```
# Species

# Breed
