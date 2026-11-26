  13th November 2026
  - ASK Automotive integration review.
  - RIL User integration - RIL Router - blocker on diff of users.

  16th November 2026 - 21st November, 2026
- RRL SPOT - https://linear.app/aerchain/issue/ATL-4204/sso-implementation-for-buyer-and-vendor-login-in-retail-uat
- RIL Expeditor ID in integration - needs clarity.
  
  
  so what will the entire url be for the ril router? explain: We need to choose: skip labels that have no Atlas dimension (small mapping change), or make item category a restricted dimension in Atlas.
  
  
  Jarvis has 19,102 RIL users (18,935 active) and Atlas has 18,776 (18,775 active, 1 deleted).
Jarvis has more RIL users than Atlas, by 326 in total and 160 active.
About 500 users who exist in both systems also have Atlas groups that don’t match their Jarvis role.

---
Move RIL things to UAT


Anyone could copy that URL, so those two only _identify_ Aerchain. Two more checks make it safe:

- **`redirect_uri` has to be on the list registered for that `client_id`.** Scalekit only ever sends the one-time code back to `https://<jarvis>/auth/capp/login/callback/sso`. A fake site can’t use our `client_id` to receive codes.
- **Redeeming the code needs `client_secret`.** jarvis swaps the code for the ID token server to server (`authenticateWithCode`), and that call carries the secret. Only Aerchain’s server has it, so a stolen code is useless to anyone else.x