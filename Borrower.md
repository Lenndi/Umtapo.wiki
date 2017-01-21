## GET borrowers

Return all borrowers records;
Optional : pagination.

### URL Params

### Path Params
Optional (page, size) : Pagination
Optional contains : LIKE ‘%contains’ : search borrowers with name contains "contains" letters

#### Required

### Filters

### Success Response

  * **Code:** 200 <br>
    **Content:** 
{
  "content": [
    {
      "id": 3,
      "name": "lalala",
      "comment": null,
      "birthday": "2016-11-30T00:00:00Z",
      "quota": 3,
      "emailOptin": true,
      "address": {
        "id": 3,
        "address1": "azd",
        "address2": "azdzd",
        "zip": "sqd",
        "city": "azdd",
        "phone": "azazd",
        "email": "azd@azd.com"
      },
      "subscriptions": [
        {
          "id": 3,
          "start": "2016-12-06T00:00:00Z",
          "end": "2015-12-25T20:42:34.117Z",
          "contribution": 12,
          "borrower": null,
          "library": null
        }
      ],
      "loans": [],
      "library": null
    },
    {
      "id": 4,
      "name": "lalala",
      "comment": null,
      "birthday": "2016-11-30T00:00:00Z",
      "quota": 3,
      "emailOptin": true,
      "address": {
        "id": 4,
        "address1": "azd",
        "address2": "azdzd",
        "zip": "sqd",
        "city": "azdd",
        "phone": "azazd",
        "email": "azd@azd.com"
      },
      "subscriptions": [
        {
          "id": 4,
          "start": "2016-12-06T00:00:00Z",
          "end": "2015-12-25T20:42:34.117Z",
          "contribution": 12,
          "borrower": null,
          "library": null
        }
      ],
      "loans": [],
      "library": null
    }
  ],
  "last": true,
  "totalPages": 1,
  "totalElements": 2,
  "sort": null,
  "number": 0,
  "size": 0,
  "first": true,
  "numberOfElements": 2
}
  * **Code:** 204 <br>
    **Content:** `{ message : "No record found" }`
 
### Error Response

  * **Code:** 503 SERVICE UNAVAILABLE <br>




## GET borrowers/:id

Return one borrower record;

### URL Params

id=[integer] borrower id in database.

#### Required

### Filters

### Success Response

  * **Code:** 200 <br>
    **Content:** 
`{
    "id": 1,
    "name": "azd",
    "comment": null,
    "birthday": 1483574400,
    "quota": 1,
    "emailOptin": null,
    "address": {
      "id": 1,
      "address1": "adz",
      "address2": "azd",
      "zip": "azd",
      "city": "azd",
      "phone": "azd",
      "email": "azd@gmail.com"
    },
    "subscriptions": [
      {
        "id": 1,
        "start": 1484179200,
        "end": 1485907200,
        "contribution": "azd",
        "borrower": 1,
        "library": null
      }
    ],
    "loans": [],
    "library": null
  }`
  * **Code:** 204 <br>
    **Content:** `{ message : "No record found" }`
 
### Error Response

  * **Code:** 503 SERVICE UNAVAILABLE <br>