# V4 
- rfq template has `isAggregatedPr`, buyer sets it to 1 or 0 on rfq creation.
- rfq awarded, jarvis creates requisition from the award, copying that flag.
- When pr approved
	- flag = 0, the pr sends its own event to sap straight away, (which api in jarvis when the flag is zero?)
	- flag = 1, the pr parks in status `pending-batch` and sends nothing/

- A buyer opens the requisitions list in tom, ticks several `pending-batch` rows
- 
  
  
  That's what ATL-4769 asks for. When every subline of a lot is cancelled, whether through this call or earlier ones, the lot should count as deleted. If that leaves nothing live, the contract should move to Terminated.