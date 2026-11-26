### User groups
- A user groups controls what a user can do, not which records they can see.
- Permission: one action: eg. `rfx.vendors.view` or intake.edit
- Permission bundle: a named set of permissions defined in code, eg. `sourcing_access` or `award_access`.
- User group: a set of bundles. users join groups.


Two kinds of groups:

| Type   | Example                                  | Where it's permissions come from         |
| ------ | ---------------------------------------- | ---------------------------------------- |
| System | Buyer, Procurement Manager, System Admin | Fixed in code. Tenants can't change them |
| Custom | "Finance Team"                           | The admin picks bundles in the UI        |

What a group does not hold
- A group has nothing about plants, purchasing groups or other dimensions. That stays on the user in `master_data_grants`.
- The **buyer group** lets Ravi create RFQs and view vendors (actions).
- Ravi's dimension grants decide which plants those RFQs can be for (data).

A group also plays a part in approvals. An approval step names a user group, and Atlas picks the approvers from that group's members who also hold an `approval`grant for the document's plant.


### Permission bundles

---
how does sap and other erps work? do they send all dimension grants in a update call (do web search)? if so why was amendLines required for intake?

---
### User Integration - RIL Router
1. Currently how are RFQs routed via RIL router. since in v4 they have create and amend endpoints
2. So we will need to follow the same for Users as well, they have multiple endpoints, so create, amend, mark_active, mark_inactive.
3. Check and go through logs and db, tva, jarivs and give me a comprehensible write of how they work, which fields are needed during amend and create, how a single record is given access to the user.
4. one more thing: when a client hits ril router, is the first leg to tva/jarvis? does that go through the following route? atlas -> TVA -> Jarvis? if jarvis succeeds then is that written to atlas?
5. What type of pattern is this?
   
   
   Explain

|   |   |   |   |
|---|---|---|---|
|C. Atlas delta mode (recommended)|Atlas applies the entries to the stored grants in the same transaction as the write.|No race. One call. The label map stays in the tenant mapping row. Complete lists stay the default for everyone else.|New core work: the planner, the mapping fold and a per-tenant setting.|

---
resolve merge conflicts on 