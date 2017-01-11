## GET items/:id

Return item.

### URL Params

#### Required

  `id=[integer]` Item id in database.

### Success Response

  * **Code:** 200 <br>
    **Content:** `{
        id : 1,
        internalId: 3545,
        type: book,
        shelfmark: {
          field1: "LEH",
          field2: "MAU",
          field3: "NOU"},
        condition: "G",
        isLoanable : true,
        purchasePrice: 12,
        currency: €,
        library : 2}`
 
### Error Response

  * **Code:** 404 NOT FOUND <br>
    **Content:** `{ error : "Item does not exist" }`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`