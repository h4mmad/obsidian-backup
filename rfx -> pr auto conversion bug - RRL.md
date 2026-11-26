  ---
  RCA: Purch. Organization not flowing from RFX → Requisition (ARC / Reliance, cust 205)

  Summary

  When an ARC Termsheet requisition was created from an ARC RFX, the Purch. Organization lookup value was dropped, while the sibling
  Purchasing Group carried over correctly. Root cause was a single misconfigured field in the requisition template — not a code defect.

  Impact

  - Who: Reliance (customer 205), ARC RFX → ARC Termsheet requisition flow.
  - What: Purch. Organization arrived empty on the requisition; every other lookup on the template flowed fine. Users had to re-enter
  it manually (and it's a field that feeds downstream SAP sync).
  - Scope: Limited to the one field on ARC Termsheet template 9244.

  Root cause

  The field-flow engine getFieldData (src/capp/services/V4/templateUtils.js:595) decides how to copy a field based on its systemKey,
  not its type:

  const isDatasetLookup = field.systemKey && !field.formulae && field.systemKey === 'datasetLookup';

  On template 9244, the Purch. Organization field (TrField 435082) was defined with type: datasetLookup but systemKey: null and an
  empty datasetLookupSettings: {}. It was the only one of 18 datasetLookup fields in the template misconfigured this way — the other 17
  (including Purchasing Group) had systemKey: 'datasetLookup' and populated settings.

  Because systemKey was null:
  1. The field skipped the datasetLookup resolution branch and fell into the generic copy path.
  2. That path runs a type-compatibility guard (templateUtils.js:664): source type lookup (from RFX 9077) ≠ destination type
  datasetLookup, so it return null — silently dropping the value.

  Purchasing Group worked precisely because its correct systemKey sent it down the datasetLookup branch, which bypasses that guard
  entirely.

  Trigger

  The field was added to ARC Termsheet only in the latest template version (v7 / 9244) and was created/saved without the datasetLookup
  system wiring that the template editor normally populates for dataset-backed lookups.

  Resolution

  Patched the field to match its working siblings:
  UPDATE "TrFields"
  SET "systemKey" = 'datasetLookup',
      "datasetLookupSettings" = '{"appId":2065,"appKey":"wfcbDVxFNHQC","fieldIdentificationKey":"default_section_name"}'::jsonb
  WHERE id = 435082;
  (App 2065 = "Purchasing Organization" dataset, key wfcbDVxFNHQC; default_section_name is its display field.) Confirmed working.

  Contributing factors

  - Silent failure: the type guard at templateUtils.js:664 drops mismatched values with no log/warning (the diagnostic console.log is
  commented out), so a misconfigured field looks identical to "no data."
  - Branch keyed on systemKey rather than type: a field can be type: datasetLookup yet not be treated as one, which is an easy
  inconsistency for template config to introduce.
