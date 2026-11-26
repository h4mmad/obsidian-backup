# Integration Error Examples — Request & Response Payloads

Source: TVA_EXTERNAL → Jarvis vendor sync (templateId 903, customerId 79). All payloads below are verbatim from the log file.

---

## Invalid email address

**Audience:** Customer update (DATA / CUSTOMER)

- **Log ID:** `2488480`
- **Stage:** `OP_INITIATED`
- **Integration Config ID:** `5`
- **Created At:** `2026-04-13 09:44:13.005+00`
- **Retry Count:** `0`
- **HTTP / Error:** `Request failed with status code 400`

### Request payload (sent to Jarvis)

```json
{
  "customerId": 79,
  "templateId": 903,
  "templateKey": null,
  "sectionValues": {
    "supplier_details": {
      "items": [
        {
          "user_details_city": "KENDRAPARA",
          "user_details_mobile": "+919937310925",
          "user_details_activity": "ABEH",
          "user_details_landline": "+919937310925",
          "user_details_user_name": "RABINDRA MOHAN",
          "user_details_vendor_code": "0000319277",
          "user_details_email_address": ""
        }
      ],
      "templateId": 903,
      "supplier_details_city": "KENDRAPARA",
      "supplier_details_name": "SRI BALDEVJEW FILLING STATION",
      "supplier_details_notes": "",
      "supplier_details_region": "OR",
      "supplier_details_street": "",
      "block_information_h_flag": "",
      "supplier_details_country": "IN",
      "supplier_details_pincode": 754211,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0000319277",
      "supplier_details_attachments": [],
      "block_information_posting_block": "LOCL",
      "supplier_details_address_line_1": "BHASKAR TALKIES COMPOUND , P.O / P.S / DIST - KENDRAPARA",
      "block_information_block_function": "Suspended - GST Cancelled/Suspended (19)",
      "supplier_details_telephone_number": 919937310925,
      "block_information_purchasing_block": "ABCFS6567P",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": "X"
    },
    "block_information": {
      "items": [
        {
          "user_details_city": "KENDRAPARA",
          "user_details_mobile": "+919937310925",
          "user_details_activity": "ABEH",
          "user_details_landline": "+919937310925",
          "user_details_user_name": "RABINDRA MOHAN",
          "user_details_vendor_code": "0000319277",
          "user_details_email_address": ""
        }
      ],
      "templateId": 903,
      "supplier_details_city": "KENDRAPARA",
      "supplier_details_name": "SRI BALDEVJEW FILLING STATION",
      "supplier_details_notes": "",
      "supplier_details_region": "OR",
      "supplier_details_street": "",
      "block_information_h_flag": "",
      "supplier_details_country": "IN",
      "supplier_details_pincode": 754211,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0000319277",
      "supplier_details_attachments": [],
      "block_information_posting_block": "LOCL",
      "supplier_details_address_line_1": "BHASKAR TALKIES COMPOUND , P.O / P.S / DIST - KENDRAPARA",
      "block_information_block_function": "Suspended - GST Cancelled/Suspended (19)",
      "supplier_details_telephone_number": 919937310925,
      "block_information_purchasing_block": "ABCFS6567P",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": "X"
    },
    "notes_and_attachments": {
      "items": [
        {
          "user_details_city": "KENDRAPARA",
          "user_details_mobile": "+919937310925",
          "user_details_activity": "ABEH",
          "user_details_landline": "+919937310925",
          "user_details_user_name": "RABINDRA MOHAN",
          "user_details_vendor_code": "0000319277",
          "user_details_email_address": ""
        }
      ],
      "templateId": 903,
      "supplier_details_city": "KENDRAPARA",
      "supplier_details_name": "SRI BALDEVJEW FILLING STATION",
      "supplier_details_notes": "",
      "supplier_details_region": "OR",
      "supplier_details_street": "",
      "block_information_h_flag": "",
      "supplier_details_country": "IN",
      "supplier_details_pincode": 754211,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0000319277",
      "supplier_details_attachments": [],
      "block_information_posting_block": "LOCL",
      "supplier_details_address_line_1": "BHASKAR TALKIES COMPOUND , P.O / P.S / DIST - KENDRAPARA",
      "block_information_block_function": "Suspended - GST Cancelled/Suspended (19)",
      "supplier_details_telephone_number": 919937310925,
      "block_information_purchasing_block": "ABCFS6567P",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": "X"
    },
    "supplier_details_user_details": [
      {
        "user_details_city": "KENDRAPARA",
        "user_details_mobile": "+919937310925",
        "user_details_activity": "ABEH",
        "user_details_landline": "+919937310925",
        "user_details_user_name": "RABINDRA MOHAN",
        "user_details_vendor_code": "0000319277",
        "user_details_email_address": ""
      }
    ]
  }
}
```

### Response payload (received from Jarvis)

```json
{
  "reason": "Invalid email address",
  "success": 0
}
```

### Error stack (top frame)

`AxiosError: Request failed with status code 400`


---

## Invalid phone number format

**Audience:** Customer update (DATA / CUSTOMER)

- **Log ID:** `2545153`
- **Stage:** `OP_INITIATED`
- **Integration Config ID:** `5`
- **Created At:** `2026-04-14 09:59:14.17+00`
- **Retry Count:** `0`
- **HTTP / Error:** `Request failed with status code 400`

### Request payload (sent to Jarvis)

```json
{
  "customerId": 79,
  "templateId": 903,
  "templateKey": null,
  "sectionValues": {
    "supplier_details": {
      "items": [
        {
          "user_details_city": "VELIZY-VILLACOUBLAY",
          "user_details_mobile": "+6598958396",
          "user_details_activity": "ABDEHJO",
          "user_details_landline": "+6598958396",
          "user_details_user_name": "JULIAN",
          "user_details_vendor_code": "0003504725",
          "user_details_email_address": "J.HAMDAN@ATEME.COM"
        }
      ],
      "templateId": 903,
      "supplier_details_city": "VELIZY-VILLACOUBLAY",
      "supplier_details_name": "ATEME SA",
      "supplier_details_notes": "",
      "supplier_details_region": "78",
      "supplier_details_street": "",
      "block_information_h_flag": "M",
      "supplier_details_country": "FR",
      "supplier_details_pincode": 78140,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0003504725",
      "supplier_details_attachments": [],
      "block_information_posting_block": "IMPT",
      "supplier_details_address_line_1": "6 RUE DEWOITINE VELIZY-VILLACOUBLAY",
      "block_information_block_function": "Data Validation not done (13)",
      "supplier_details_telephone_number": 6598958396,
      "block_information_purchasing_block": "AAPCA9646Q",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": ""
    },
    "block_information": {
      "items": [
        {
          "user_details_city": "VELIZY-VILLACOUBLAY",
          "user_details_mobile": "+6598958396",
          "user_details_activity": "ABDEHJO",
          "user_details_landline": "+6598958396",
          "user_details_user_name": "JULIAN",
          "user_details_vendor_code": "0003504725",
          "user_details_email_address": "J.HAMDAN@ATEME.COM"
        }
      ],
      "templateId": 903,
      "supplier_details_city": "VELIZY-VILLACOUBLAY",
      "supplier_details_name": "ATEME SA",
      "supplier_details_notes": "",
      "supplier_details_region": "78",
      "supplier_details_street": "",
      "block_information_h_flag": "M",
      "supplier_details_country": "FR",
      "supplier_details_pincode": 78140,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0003504725",
      "supplier_details_attachments": [],
      "block_information_posting_block": "IMPT",
      "supplier_details_address_line_1": "6 RUE DEWOITINE VELIZY-VILLACOUBLAY",
      "block_information_block_function": "Data Validation not done (13)",
      "supplier_details_telephone_number": 6598958396,
      "block_information_purchasing_block": "AAPCA9646Q",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": ""
    },
    "notes_and_attachments": {
      "items": [
        {
          "user_details_city": "VELIZY-VILLACOUBLAY",
          "user_details_mobile": "+6598958396",
          "user_details_activity": "ABDEHJO",
          "user_details_landline": "+6598958396",
          "user_details_user_name": "JULIAN",
          "user_details_vendor_code": "0003504725",
          "user_details_email_address": "J.HAMDAN@ATEME.COM"
        }
      ],
      "templateId": 903,
      "supplier_details_city": "VELIZY-VILLACOUBLAY",
      "supplier_details_name": "ATEME SA",
      "supplier_details_notes": "",
      "supplier_details_region": "78",
      "supplier_details_street": "",
      "block_information_h_flag": "M",
      "supplier_details_country": "FR",
      "supplier_details_pincode": 78140,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0003504725",
      "supplier_details_attachments": [],
      "block_information_posting_block": "IMPT",
      "supplier_details_address_line_1": "6 RUE DEWOITINE VELIZY-VILLACOUBLAY",
      "block_information_block_function": "Data Validation not done (13)",
      "supplier_details_telephone_number": 6598958396,
      "block_information_purchasing_block": "AAPCA9646Q",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": ""
    },
    "supplier_details_user_details": [
      {
        "user_details_city": "VELIZY-VILLACOUBLAY",
        "user_details_mobile": "+6598958396",
        "user_details_activity": "ABDEHJO",
        "user_details_landline": "+6598958396",
        "user_details_user_name": "JULIAN",
        "user_details_vendor_code": "0003504725",
        "user_details_email_address": "J.HAMDAN@ATEME.COM"
      }
    ]
  }
}
```

### Response payload (received from Jarvis)

```json
{
  "reason": "Invalid phone number format",
  "success": 0
}
```

### Error stack (top frame)

`AxiosError: Request failed with status code 400`


---

## HTTP 502 Cloudflare Bad Gateway

**Audience:** Internal ticket (INFRA / INTERNAL)

- **Log ID:** `2730078`
- **Stage:** `SENT_TO_JARVIS`
- **Integration Config ID:** `5`
- **Created At:** `2026-04-20 06:39:05.12+00`
- **Retry Count:** `0`
- **HTTP / Error:** `Request failed with status code 502`

### Error stack (top frame)

`AxiosError: Request failed with status code 502`


---

## HTTP 503 Service Unavailable

**Audience:** Internal ticket (INFRA / INTERNAL)

- **Log ID:** `2609813`
- **Stage:** `SENT_TO_JARVIS`
- **Integration Config ID:** `34`
- **Created At:** `2026-04-16 05:45:45.27+00`
- **Retry Count:** `0`
- **HTTP / Error:** `Request failed with status code 503`

### Response payload (received from Jarvis)

```html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>503 Service Unavailable</title>
</head><body>
<h1>Service Unavailable</h1>
<p>The server is temporarily unable to service your
request due to maintenance downtime or capacity
problems. Please try again later.</p>
<hr>
<address>Apache/2.4.52 (Ubuntu) Server at jarvis.aerchain.io Port 80</address>
</body></html>

```

### Error stack (top frame)

`AxiosError: Request failed with status code 503`


---

## Axios timeout 120000ms exceeded

**Audience:** Internal ticket (INFRA / INTERNAL)

- **Log ID:** `2769756`
- **Stage:** `OP_INITIATED`
- **Integration Config ID:** `5`
- **Created At:** `2026-04-21 04:47:33.68+00`
- **Retry Count:** `0`
- **HTTP / Error:** `timeout of 120000ms exceeded`
- `"/integration/tva/supplier/upsert"`
- session-id: 166b014c-6caf-4d98-8eff-ac6a9b081c5d
- Timeout occured at: `2026-04-21 04:47:33`
- Finished processing at: ``2026-04-21 04:55:31``
- Log link: https://onenr.io/00jlyrnkdQW
- Transaction link: https://onenr.io/0EjOarWbAw6

```sql
  CREATE INDEX CONCURRENTLY suppliers_customerid_reference_idx
    ON public."Suppliers" ("customerId", "reference");
```

### Request payload (sent to Jarvis)

```json
{
  "customerId": 79,
  "templateId": 903,
  "templateKey": null,
  "sectionValues": {
    "supplier_details": {
      "items": [
        {
          "user_details_city": "CHENNAI",
          "user_details_mobile": "+917718838134",
          "user_details_activity": "BEH",
          "user_details_landline": "+917718838134",
          "user_details_user_name": "SURESH",
          "user_details_vendor_code": "0003290608",
          "user_details_email_address": "RJIL.CARRIERSETTLEMENTS@RIL.COM"
        }
      ],
      "templateId": 903,
      "supplier_details_city": "CHENNAI",
      "supplier_details_name": "RELIANCE JIO INFOCOMM LIMITED",
      "supplier_details_notes": "",
      "supplier_details_region": "TN",
      "supplier_details_street": "DR. RADHAKRISHNAN SALAI, MYLAPORE,",
      "block_information_h_flag": "",
      "supplier_details_country": "IN",
      "supplier_details_pincode": 600004,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0003290608",
      "supplier_details_attachments": [],
      "block_information_posting_block": "RELG",
      "supplier_details_address_line_1": "C/O RELIANCE INDUSTRIES LIMITED, A1 TOWERS, 5TH FLOOR,89,",
      "block_information_block_function": "",
      "supplier_details_telephone_number": 917718838134,
      "block_information_purchasing_block": "AABCI6363G",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": ""
    },
    "block_information": {
      "items": [
        {
          "user_details_city": "CHENNAI",
          "user_details_mobile": "+917718838134",
          "user_details_activity": "BEH",
          "user_details_landline": "+917718838134",
          "user_details_user_name": "SURESH",
          "user_details_vendor_code": "0003290608",
          "user_details_email_address": "RJIL.CARRIERSETTLEMENTS@RIL.COM"
        }
      ],
      "templateId": 903,
      "supplier_details_city": "CHENNAI",
      "supplier_details_name": "RELIANCE JIO INFOCOMM LIMITED",
      "supplier_details_notes": "",
      "supplier_details_region": "TN",
      "supplier_details_street": "DR. RADHAKRISHNAN SALAI, MYLAPORE,",
      "block_information_h_flag": "",
      "supplier_details_country": "IN",
      "supplier_details_pincode": 600004,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0003290608",
      "supplier_details_attachments": [],
      "block_information_posting_block": "RELG",
      "supplier_details_address_line_1": "C/O RELIANCE INDUSTRIES LIMITED, A1 TOWERS, 5TH FLOOR,89,",
      "block_information_block_function": "",
      "supplier_details_telephone_number": 917718838134,
      "block_information_purchasing_block": "AABCI6363G",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": ""
    },
    "notes_and_attachments": {
      "items": [
        {
          "user_details_city": "CHENNAI",
          "user_details_mobile": "+917718838134",
          "user_details_activity": "BEH",
          "user_details_landline": "+917718838134",
          "user_details_user_name": "SURESH",
          "user_details_vendor_code": "0003290608",
          "user_details_email_address": "RJIL.CARRIERSETTLEMENTS@RIL.COM"
        }
      ],
      "templateId": 903,
      "supplier_details_city": "CHENNAI",
      "supplier_details_name": "RELIANCE JIO INFOCOMM LIMITED",
      "supplier_details_notes": "",
      "supplier_details_region": "TN",
      "supplier_details_street": "DR. RADHAKRISHNAN SALAI, MYLAPORE,",
      "block_information_h_flag": "",
      "supplier_details_country": "IN",
      "supplier_details_pincode": 600004,
      "block_information_deleted": "",
      "supplier_details_district": "",
      "supplier_details_email_id": "",
      "supplier_details_reference": "0003290608",
      "supplier_details_attachments": [],
      "block_information_posting_block": "RELG",
      "supplier_details_address_line_1": "C/O RELIANCE INDUSTRIES LIMITED, A1 TOWERS, 5TH FLOOR,89,",
      "block_information_block_function": "",
      "supplier_details_telephone_number": 917718838134,
      "block_information_purchasing_block": "AABCI6363G",
      "block_information_central_posting_block": "",
      "block_information_central_purchasing_block": ""
    },
    "supplier_details_user_details": [
      {
        "user_details_city": "CHENNAI",
        "user_details_mobile": "+917718838134",
        "user_details_activity": "BEH",
        "user_details_landline": "+917718838134",
        "user_details_user_name": "SURESH",
        "user_details_vendor_code": "0003290608",
        "user_details_email_address": "RJIL.CARRIERSETTLEMENTS@RIL.COM"
      }
    ]
  }
}
```

### Response payload (received from Jarvis)

```
null  (no response body — client aborted before a response was received)
```

### Error stack (top frame)

`AxiosError: timeout of 120000ms exceeded`


---