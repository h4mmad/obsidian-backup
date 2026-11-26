
# 401

`Credentials` in `UAT` store encrypted data:
`AuthConfig` ID is 142.
`ENCRYPTION_KEY="59d97b1ef8b159ea111f32ff0cb4a97f"`

```js
import { decryptAuthDetails } from "../src/utils/encryption";

const encryptedCredentials = "50e978cde4e9ad06c6e75fd5385663c7:6f4c2aaf7f6c76907923cc22185039f1fe21c2dde1847ecc547aa59d146420c73aa80429d0dd1d487862ae9cb7e0e326d415b920058ced6345e4fcb02122828199470f28dfc1cb39dbd9ee64d15f04637536cd4d19a09188b7b911a6602d3d716194930066ade2b9f298fde987906f69d82516496fa7958a936eaee108734044a008c80c274fea5c687e752706427516469deaed07c9c16c7557198c7405f1362be99965a579736f4467cf530b68aa9d37662f0fb2de53e91198e8ed1008dedb025b6e23cc48f5aaa27d6079611d68ab";


const creds = decryptAuthDetails(encryptedCredentials);

console.log(JSON.stringify(creds, null, 2));

```

Using the above script  decrypted the following:

```json
{
  "tokenEndpoint": "https://iamhcppd.ril.com/oauth2/token",
  "headers": {
    "Authorization": "Basic [REDACTED]"
  },
  "connectionName": "RIL PPD Oauth",
}
```

The following curl was then made:

```bash
curl -X POST "https://iamhcppd.ril.com/oauth2/token" \
  -H "Authorization: Basic [REDACTED]" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials"
```

The following JWT was returned

```json
{"access_token":"[REDACTED]","scope":"default","token_type":"Bearer","expires_in":3600}
```

The JWT was decoded using Base64.
```json
{
    "sub": "aashika.agrawal",
    "aut": "APPLICATION",
    "aud": "atZOECE6tlToTKEpViKfZtHcki4a",
    "nbf": 1773125043,
    "azp": "atZOECE6tlToTKEpViKfZtHcki4a",
    "scope": "default",
    "iss": "https://iamhcppd.ril.com/oauth2/token",
    "exp": 1773128643,
    "iat": 1773125043,
    "jti": "e6e990fd-37fa-4086-ae04-36855d3f7715"
}
```

So the code handles this correctly — `clientId`/`clientSecret` in body and `Authorization: Basic` in headers are two different but both valid OAuth 2.0 client authentication methods, and the code supports both.

```bash
TOKEN=$(curl -s -X POST "https://iamhcppd.ril.com/oauth2/token" \
  -H "Authorization: Basic [REDACTED]" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

curl -X POST "https://apigwhcppd.ril.com/PNC_NJ_AdapterService/1.0.0/proxy/aerchainlpp/api/lppFunction" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"items": []}'

```

```js
"axiosData": {
    "code": "900901",
    "message": "Invalid Credentials",
    "description": "Access failure for API: /PNC_NJ_AdapterService/1.0.0, version: 1.0.0 status: (900901) - Invalid Credentials. Make sure you have provided the correct security credentials"
  }

```

PROD:
```js
"axiosData": {
    "code": "900901",
    "message": "Invalid Credentials",
    "description": "Invalid JWT token. Make sure you have provided the correct security credentials"
  }
```


```bash

TOKEN=$(curl -s -X POST "https://iamhc.ril.com/oauth2/token" \
  -H "Authorization: Basic [REDACTED]" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

curl -X POST "https://apigwhc.ril.com/PNC_NJ_AdapterService/1.0.0/proxy/aerchainlpp/api/lppFunction" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"items": []}'

```


```mermaid

sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant Map as inflightFetches Map
    participant IAM as Token Endpoint
    participant LPP as LPP API

    Note over A,B: Both arrive at the same time

    A->>Map: get(key) → undefined
    A->>Map: set(key, Promise)
    B->>Map: get(key) → A's Promise ✅

    A->>IAM: POST /oauth2/token
    IAM-->>A: tokenA
    A->>Map: delete(key) [.finally()]

    Note over A,B: Both now have tokenA

    par Concurrent API calls (same token = no invalidation)
        A->>LPP: Bearer tokenA → ✅ 200
        B->>LPP: Bearer tokenA → ✅ 200
    end


```

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant Map as inflightFetches Map
    participant IAM as Token Endpoint
    participant LPP as LPP API

    Note over A,B: B arrives AFTER A's token fetch completes (gap scenario)

    A->>Map: get(key) → undefined
    A->>Map: set(key, Promise)
    A->>IAM: POST /oauth2/token
    IAM-->>A: tokenA
    A->>Map: delete(key) [.finally()]

    Note over B: B arrives here, map is already empty
    B->>Map: get(key) → undefined
    B->>Map: set(key, Promise)
    B->>IAM: POST /oauth2/token
    IAM-->>B: tokenB ⚠️ invalidates tokenA
    B->>Map: delete(key)

    par Concurrent API calls (different tokens)
        A->>LPP: Bearer tokenA → ❌ 401
        B->>LPP: Bearer tokenB → ✅ 200
    end


```


----
this is the error:
when creating inbound intake, what is happening is the following:
in the ui, all sections are not selected, due to this even though only mandatory is sent, the error says to include other fields and sections as well.
