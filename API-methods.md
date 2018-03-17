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
## Response
| field         | type           | description  |
| ------------- |:-------------:| ----- |
| id      | integer | unique identifier for the entity |
| name      | string | name of the entity |
| email      | string | contact email for this entity |
| location      | string | adress where you can find this entity |

# Animals
## Facts
## Arguments
## Response
# Species
## Facts
## Arguments
## Response
# Breed
## Facts
## Arguments
## Response