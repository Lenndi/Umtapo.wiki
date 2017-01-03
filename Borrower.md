## GET borrowers

Return all borrowers records;

### URL Params

#### Required

### Filters

### Success Response

  * **Code:** 200 <br>
    **Content:** 
`[
  {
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
  },
  {
    "id": 3,
    "name": "az",
    "comment": null,
    "birthday": 1483747200,
    "quota": 1,
    "emailOptin": true,
    "address": {
      "id": 3,
      "address1": "azd",
      "address2": "azd",
      "zip": "az",
      "city": "azd",
      "phone": "ad",
      "email": "aazd@azd.com"
    },
    "subscriptions": [
      {
        "id": 3,
        "start": 1484352000,
        "end": 1484524800,
        "contribution": "azdzad@azd.com",
        "borrower": 3,
        "library": null
      }
    ],
    "loans": [],
    "library": null
  }
]`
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