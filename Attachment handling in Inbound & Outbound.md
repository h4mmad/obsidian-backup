- Check where are attachments stored in db.
## Inbound
- Open TOM, create a purchase order
- Add an attachment
- create console logs
- trace the attachment


### Outbound
- When a user creates a PO in Aerchain:
- Understand `createPayload` function.
- TVA converts attachments to Base64, why Base64?
- 

1. Force download with Content-Disposition: attachment in presigned URLs


try to execute code with attachments

what does Adds filename to Content-Disposition header do

are 
---
In which table are templates stored
how is transaction queued for sync to tva
does convertFiletoBase64 formatter have a role to play or all files are converted to base64 before sending to external system.
how does `isFromTVA` stop loops

explain:
Jarvis limits concurrent S3 operations:
  const limit = promiseLimit(5);  // Max 5 concurrent S3 calls
  await Promise.all(attachments.map(a => limit(() => processAttachment(a))));

mapper configs


explain in deatail when sqs is used as secondary