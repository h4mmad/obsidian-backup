1. for checking supplier, the whole thing is being queried, we can just check the id.
2. Add index for supplier.

https://onenr.io/0gR7zm29Xwo


```SELECT "id", "name", "gstin", "slug", "code", "codeSlug", "active", "aerSource", "minimumSuppliersForQuoteRequest", "minimumSuppliersForAuctionRequest", "primaryContactName", "primaryContactMobile", "primaryContactLandline", "domain", "autogenerateProductCategory", "defaultPaymentDate", "hasAllowedCurrencies", "visibilityToVendorDashboard", "restrictSupplierOnboarding", "logoUrl", "productMasterSettings", "productFieldList", "productUserDefinedFields", "purchaseOrderUserDefinedFields", "invoiceUserDefinedFields", "inwardsUserDefinedFields", "inwardItemsUserDefinedFields", "requisitionsUserDefinedFields", "autoSelectApprovers", "isCostCenterMandatory", "isCostCenterRequired", "costCenterLabelName", "isLedgerMandatory", "isLedgerRequired", "dimensionOneLabelName", "isDimensionOneMandatory", "isDimensionOneRequired", "dimensionTwoLabelName", "isDimensionTwoMandatory", "isDimensionTwoRequired", "dimensionThreeLabelName", "isDimensionThreeMandatory", "isDimensionThreeRequired", "ledgerLableName", "approvalType", "automationSettings", "enableInvoiceAutoMatching", "quoteAnalysisSettings", "reorderQuantityPercentageFlag", "enableQRAutoFollowUpMails", "enablePOAutoFollowUpMails", "isBarcodeRequired", "chatVisibility", "supportChatVisibility", "enableInvoiceEmailExtraction", "disableAuthentication", "enableSapPOIntegrationReport", "isDepartmentMandatory", "isDepartmentRequired", "isHSNRequired", "departmentLableName", "enableInvoiceExtraction", "enableGSTRecon", "enableGSTValidationforVendor", "gstAuthToken", "enableAWSExtraction", "enableHypatosExtraction", "enableManualAccounting", "preferredTaxGroup", "enableDocumentSplitForOCR", "spendAnalyticsSetting", "enablePOCodeGeneration", "analyticsProjectId", "customDashboard", "disableSupplierPOEmail", "broadcastHeaderUrl", "broadcastFooterUrl", "enableRcm", "enableManualOCRDocumentSplit", "disableRcApprover", "enableSupplierPreferredPaymentTerms", "priceDecimalPlaces", "quantityDecimalPlaces", "enableSupplierBankingIntegratio...
```



![[Pasted image 20260514215847.png]]


https://onenr.io/0oQDrq2GaRy


SELECT "TrTemplate"."id", "TrTemplate"."label", "TrTemplate"."active", "TrTemplate"."isDefault", "TrTemplate"."templateKey", "TrTemplate"."sectionOrder", "TrTemplate"."groupingKeys", "TrTemplate"."groupingKeyDetails", "TrTemplate"."transactionType", "TrTemplate"."type", "TrTemplate"."settings", "TrTemplate"."description", "TrTemplate"."version", "TrTemplate"."schema", "TrTemplate"."conversionSettings", "TrTemplate"."createdAt", "TrTemplate"."updatedAt", "TrTemplate"."appId", "TrTemplate"."customerId", "TrTemplate"."latestTemplateId", "Sections"."id" AS "Sections.id", "Sections"."label" AS "Sections.label", "Sections"."slug" AS "Sections.slug", "Sections"."active" AS "Sections.active", "Sections"."type" AS "Sections.type", "Sections"."key" AS "Sections.key", "Sections"."fieldOrder" AS "Sections.fieldOrder", "Sections"."parentSectionKey" AS "Sections.parentSectionKey", "Sections"."groupSectionKey" AS "Sections.groupSectionKey", "Sections"."isGroupedSection" AS "Sections.isGroupedSection", "Sections"."sectionOrder" AS "Sections.sectionOrder", "Sections"."enableGroups" AS "Sections.enableGroups", "Sections"."consolidatedItemsCount" AS "Sections.consolidatedItemsCount", "Sections"."allowedFunctionalities" AS "Sections.allowedFunctionalities", "Sections"."subType" AS "Sections.subType", "Sections"."enableItemDeletion" AS "Sections.enableItemDeletion", "Sections"."consolidationSettings" AS "Sections.consolidationSettings", "Sections"."enableAdditionalLineItem" AS "Sections.enableAdditionalLineItem", "Sections"."viewTypes" AS "Sections.viewTypes", "Sections"."enableSubItems" AS "Sections.enableSubItems", "Sections"."isProtected" AS "Sections.isProtected", "Sections"."defaultCollapse" AS "Sections.defaultCollapse", "Sections"."createdAt" AS "Sections.createdAt", "Sections"."updatedAt" AS "Sections.updatedAt", "Sections"."customerId" AS "Sections.customerId", "Sections"."templateId" AS "Sections.templateId", "Sections->Fields"."id" AS "Sections.Fields.id", "Sections->Field...


![[Pasted image 20260514220003.png]]

https://onenr.io/0bRmY7BvVRy

![[Pasted image 20260514220214.png]]


Mjg5Mzk0MXxBUE18QVBQTElDQVRJT058MTA4MDQzOTA2NA

https://onenr.io/0EjOaLV9bw6