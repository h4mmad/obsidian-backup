how does our onboarding form work vs onboardx, and does it check the same fields
- What is the difference between vendor.amended vs vendor.updated?

## `vendor.amended`
- A governed onboarding amendment, It only happens when a buyer explicitly reopens onboarding on an already-registered vendor.
- `vendor.amended` means "an approved change to the vendor's onboarding record went through the full amendment/approval lifecycle"

## vendor.updated
- Plain master record edit.
- On Wed, 19 Aug, no producer. So outbound won't fire.
- Is there a reason why no producer.


One nuance: a contact is a part of the onboarding snapshot. So if you change a contact as part of a reopened onboarding amendment (reopen -> edit form incl. contacts -> re-approve), that flows out as vendor.amended, but a standalone contact edit on an already-registered vendor - outside an amendment cycle - is invisible to the webhook platform.