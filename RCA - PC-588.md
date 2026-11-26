RCA (Updated with Commit Evidence)
What Actually Happened — Two Bugs, One Failure

Bug 1 — `integrationStateController` matched configs with `templateId = null` (f808b87)
File: integrationStateController.js
The `findOneByTransactionId` method queried for the published outbound config using only `transactionType`, with no filter on `templateId`:

// BEFORE (broken)
where: {
  direction: 'out',
  status: 'published',
  customerId,
  transactionType       // ← no templateId filter
}

A config with `templateId = null` existed for `transactionType = 'rfx'`. This query happily returned that null-templateId config. That config's linked `AuthConfig` had stale/test credentials (`relianceadmin@noemail.com / 12345`) — producing the error:

Integration failed - CLIENT_ERP - Invalid Credentials: relianceadmin@noemail.com 12345

The fix (from the diff in your screenshot):

// AFTER (fixed)
where: {
  direction: 'out',
  status: 'published',
  customerId,
  transactionType,
  templateId: {
    [Op.ne]: null,    // ← skip null-templateId configs
  }
}

This forced the query to only match configs where `templateId` is populated (948), which had the correct credentials.

---

Bug 2 — `RfxTransaction` was missing `updateOne()` (d519d25)
File: RfxTransaction.js
In `tvaService.syncCustomerTransactions`, when the ERP call fails, the code tries to mark the transaction `sync-failed`:

// tvaService.js:167
if (typeof transaction?.updateOne === 'function') {
  await transaction.updateOne(transactionId, { status: 'sync-failed' }, cappAuth);
}

`RfxTransaction` had no `updateOne` method, so the `typeof` guard meant the status update was silently skipped. Even after the ERP error, the transaction remained stuck at `pending-sync` rather than advancing to `sync-failed` — making it invisible to normal failure monitoring.

The fix: `updateOne()` was added to `RfxTransaction`:

async updateOne(transactionId, updateFields = {}, auth) {
  if (transactionId) {
    const quoteRequestController = new QuoteRequestController(auth.customerId, auth?.transaction);
    const [updatedCount] = await quoteRequestController.updateById(updateFields, transactionId);
    return { success: true, updatedCount };
  }
}

---

Commit 3 (f8ee6a6) — Dev auth cleanup
The `authService.js` dev bypass was temporarily changed to `customerId: 156, userId: 4565` (Reliance's account) to reproduce the issue locally, then immediately reverted. Not a functional change.

---

Complete Failure Chain

RFX transaction created (templateId=948)
          ↓
tvaService.syncCustomerTransactions runs
  → queries WHERE templateId=948 → no published config found (only null-templateId config exists)
  → configMap = null → early return
  → transaction stays "pending-sync" (silently, no error logged)
          ↓
Manual retrigger triggered via integrationStateController
  → queries WHERE transactionType='rfx' (no templateId filter)
  → matches the null-templateId config → picks up stale AuthConfig
  → ERP rejects credentials (relianceadmin@noemail.com / 12345)
  → CLIENT_ERP - Invalid Credentials thrown
          ↓
Error caught in tvaService → tries transaction.updateOne(id, {status:'sync-failed'})
  → updateOne missing on RfxTransaction → typeof check skips it
  → transaction STILL stuck at "pending-sync" (not even moved to sync-failed)

---

Fixes Applied

Commit     | Change                                                        | Effect
-----------|---------------------------------------------------------------|-------------------------------------------------------
f808b87    | integrationStateController: added templateId: { [Op.ne]: null } | Retrigger now skips null-templateId configs, finds the correct one with valid credentials
d519d25    | RfxTransaction: added updateOne()                             | Failed syncs now correctly mark the transaction as sync-failed instead of staying stuck
f8ee6a6    | authService: reverted dev bypass                              | Cleanup only