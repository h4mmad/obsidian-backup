1. Sourcing happens at legal entity level. - explain what do you mean by this?
	1. Is the legal entities registration used for sourcing (main vendor gstin?)
	2. Are the users attached to the legal entity?
2. One vendor row, multiple tax registrations.
3. Should users be associated to the legal entity or per tax registration


Two different tables, one vendor many tax registrations.


---

vendors

| id  | name  | externalRef |
| --- | ----- | ----------- |
| 1   | VEN-1 | 1234        |

tax_registrations

| id  | vendor_id | externalRef | is_primary |
| --- | --------- | ----------- | ---------- |
| 1   | 1         | 1234        | true       |
|     |           |             |            |

vendor_users - should vendor_users be attached to the legal entity level or per tax_registration?

| id  | name     | email              |
| --- | -------- | ------------------ |
| 1   | John Doe | john_doe@gmail.com |
| 2   | Jane Doe | jane_doe@gmail.com |

