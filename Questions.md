i mean if the rfq code is different for different customers, the same supplier will have no uniform rfq code structure through which they can search or perform operations on

- What are the 4 types of GRN on Aerchain
- What are the 4 types of Invoice on Aerchain
- If stock inward describes the process, why is grn also another transaction type?
- how is the template converted to input form
- what are line items
- what is appId and how it fits into the picture
- where is the template editor ui
- so if a default template is used, then no need of integration config?
- if a a custom template is used, then need of integration config?
- What are trTemplates? is it short for transactionTemplates?
- how does patterns.some work?
- Whats the use of a normalized template? normalized section?
- What are UTMs , BAMs, UAMs etc.?
- What is a TrTemplate?
- Differences between mapper, integration config, template, how all of them come together.
- So there is always a pair of mapper configs? `requestMap` & `responseMap`
- how does static value work?
- Who creates the mapper config / structure? Is it the customer or aerchain hardcoded? also what if the erp sends new fields and values?
- So the mapper doesnt not contain the value of the fields
- so only the keys are reveresed? the transformation logic remains the same?
- help me understand --> Response mapper + Inbound, Request mapper + outbound
- What are the scnearios of reversal of mapper
- so only user input is required to create inbound mapper, erp -> jarvis, outbound mapper is created automatically ?
- What are dimensions, masters, applications, integration-management, UOMs?
- Just to be clear, templates are for ui to show forms, default templates are created by aerchain and stored alongside other client code, user can edit templates, show me ui to edit templates and create. These templates are used to create integration configs where mappers are then created through code?
- What do you mean by `API_TYPE=external` in TVA? do some requests directly hit `tva` from the external environment?
- Why are files converted to an from `base64`, whats the technical reason
	- Cause text-only systems support it
- Why in prod `IntegrationFormatters` table not seeded? - 19th Jan
 
---
# Tasks

- [ ] Understand mapper structure
	- [ ] Request vs Response mapper
	- [ ] Data flow of a mapper

---



Inbound

App Id - 1109
- cancel = 8;
- amend = 2
- create = 1


check git stash and other related info
okay so everyone on devele