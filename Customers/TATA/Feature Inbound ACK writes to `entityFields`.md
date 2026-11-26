1. There are some cases when an inbound acknowledgement sends data that needs to be written to a field defined in the template.
2. Currently only externalRef is written.
3. in v4 NSE supplier onboarding had hardcoded values in ack. in v5 tata wants to send contract id for award if value is greater than threshold this will be stored in a entityFields of award.
4. Now we need to decide the source of truth? This feature should be generic all customers should be able to use. Who will be the source of truth, will there be a rule on the template field definition `filledBy` erp or atlas similar to`requiredWhen` . should we over write an existing written field, etc. or should we write if field is empty.
5. If `filledBy` is atlas, an ERP trying to set that value will be ignored.
6. If `filledBy` is ERP, the user can't fill it in the template.
7. `filledBy` will be the decider on who gets to write that field.
8. On conversion Award -> PO, that same field will carry over since it's in entityFields. and the `requiredWhen` makes that field mandatory reads that value and auto fills it (since carry over).


if we don't store the line item ids, 


B2Yn5A5FOtfOYoczwyJtaGfh0N9cSomsGJJWfSEuOE4