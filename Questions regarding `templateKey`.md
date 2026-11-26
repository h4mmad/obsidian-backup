- Will it be unique across templates?
- What datatype will it be?
	- nanoId - unique
	- should it be numeric?



so from my understanding the new design proposal states that:

  

1. If a template is created for an app with id 1

2. An integration is created for that template. integ id 1, template 1, linked

3. Now, template is edited, version incremented, id is 2

4. Do we need to make the previous version inactive or it becomes inactive by default?

5. Lets say it gets inactive by default, then the mapping of integ id 1, template 1 is useless

6. Now we need to re-create the integration for version 2. This is a waste of time and not a proper way, causes useless records in db.

7. We need to unpublish the integration and then edit the config, on publish again the mappers are re-writen according to ui, any custom changed through backend also get wiped out, we could diff the before mapper with the new mapper and save it, however the db record still points to the old templateId. this could also be updated then what problem occurs here?


CHECK THIS FUNCITON
│  handleTemplateVersionChange(templateKey) │
