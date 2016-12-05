## GET libraries/:id

Return library informations.

### URL Params

#### Required

  `id=[integer]` Library id in database.

#### Optional

### Data Params

#### Required

#### Optional

  `optionalParameter:[string]` Optional parameter description.

### Filters

  `orderBy=[DESC, ASC]` Filter description

### Success Response

  * **Code:** 200 <br>
    **Content:** `{
        id : 1,
        name : "My village library",
        shelfMarkNb : 3,
        useDeweyClassification : true,
        subscriptionDuration : 365,
        borrowDuration : 30,
        currency : "€"}`
 
### Error Response

  * **Code:** 404 NOT FOUND <br>
    **Content:** `{ error : "Library does not exist" }`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

### Notes

This is a sample note.