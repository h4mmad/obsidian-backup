- Sample values won't work



---
`Company.js`

- When adding a company, in UI, reference is mandatory
- However, in the sequilize model reference is not mandatory, there is an inconsistency

```js
reference: {
	type: DataTypes.STRING,
},
```

- But when sending payload for `inbound`, you need to pass the `reference` value or `code`.
- Back end needs to authenticate request outside the UI
- Needs to be fixed

`general_details_currency` is required, I also need to pass reference, not currency code.
- Why are we adding exchange rate???? should use current exchange rate API.
- I think a better design would be unified currencies by aerchain, one table with a cron job or something that updates rates, no need for customer to add, all customers have access to the same table

---
```js
{
    "success": false,
    "error": "\"general_details_billing_address\" is required",
    "errors": [
        "\"general_details_billing_address\" is required"
    ],
    "data": null
}
```
