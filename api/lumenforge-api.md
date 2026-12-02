# Lumenforge Partner API

**Lumenforge Compute, Inc.** · Version 1.4 · Updated 3 November 2026

REST API for partners to manage sub-accounts for their customers, read the SKU catalog, and read the organisation's usage and invoices, plus the monthly sub-account cost report.

The Partner API lets a partner organisation create one sub-account per end customer, set spend limits, read the SKU catalog with list prices, and read the organisation's daily usage and monthly invoices.

Users of a sub-account launch GPU instances, inference endpoints and storage themselves in the console or with the `lf` command-line tool. The API does not create resources, take orders or manage subscriptions: every product is charged by usage.

> **Note:** Usage is reported at the organisation level. Per sub-account cost is available in the monthly cost report.

| Environment | Base URL |
| --- | --- |
| Production | `https://api.lumenforge.example/v1` |
| Sandbox | `https://sandbox-api.lumenforge.example/v1` |

## Contents

1. Getting started
2. Authentication
3. Sub-accounts
4. Spend limits
5. Catalog
6. Usage
7. Invoices
8. Monthly sub-account cost report

## 1. Getting started

_Environments, the sandbox project, conventions, pagination and errors._

### Sandbox project

Every organisation has a sandbox project. Sandbox API keys only work against the sandbox base URL. Sub-accounts created there are test sub-accounts that cannot launch real resources; the sandbox generates simulated daily usage for each of them so you can test usage and invoice calls. Sandbox data is reset on the first day of each month.

### Conventions

- JSON over HTTPS, UTF-8. Dates are ISO 8601; days are UTC calendar days.
- Identifiers are prefixed by type: `org_`, `sa_`, `inv_`, `inv_line_`.
- Lists are paginated with `limit` (max 100, default 25) and `cursor`; responses hold `next_cursor`, `null` on the last page.
- Money is returned as decimal strings in the organisation currency, for example `"2.241000"`.
- Send an `Idempotency-Key` header on `POST` requests; a retry with the same key within 24 hours returns the first result.
- Rate limit: 300 requests per minute per API key. Above it the API returns `429` with `Retry-After`.

### Errors

```json
{
  "error": {
    "type": "invalid_request",
    "code": "unsupported_filter",
    "message": "Usage cannot be filtered by sub_account_id. Usage is reported at the organisation level.",
    "request_id": "req_6TQ2YV"
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Invalid request or unsupported parameter |
| 401 | Missing, expired or revoked API key |
| 403 | The key lacks the required scope, or is a sandbox key used in production |
| 404 | Not found |
| 409 | Conflict with the current state |
| 429 | Rate limit exceeded |
| 500 | Internal error; retry with backoff and quote `request_id` to support |

## 2. Authentication

_Organisation API keys, scopes and the organisation profile._

The API uses organisation API keys sent as bearer tokens. An organisation owner creates keys in the console (Organisation → API keys), chooses the scopes and an optional expiry date, and copies the key once. Keys can be revoked at any time. There is no OAuth flow and no per-user API key for the Partner API.

```http
GET https://api.lumenforge.example/v1/organization HTTP/1.1
Authorization: Bearer YOUR_API_KEY
```

| Scope | Grants |
| --- | --- |
| `org.read` | Organisation profile |
| `sub_accounts.read` | Read sub-accounts and spend limits |
| `sub_accounts.write` | Create and delete sub-accounts, invite users, set spend limits |
| `catalog.read` | SKUs and list prices |
| `usage.read` | Organisation usage |
| `billing.read` | Organisation invoices |

### Get the organisation

`GET /organization`

Use this call to check a key when it is first configured. It returns the organisation, its currency and its partner discount.

**Example response**

```json
{
  "id": "org_7HQ2M",
  "name": "Tessaline Cloud Partners",
  "type": "partner",
  "currency": "USD",
  "partner_discount_percent": "10.0",
  "sub_accounts": 41,
  "created_at": "2024-05-14T16:02:11Z",
  "key": {
    "name": "commerce-platform",
    "scopes": [
      "org.read",
      "sub_accounts.write",
      "catalog.read",
      "usage.read",
      "billing.read"
    ],
    "expires_at": null
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_api_key | The key is unknown, expired or revoked |

## 3. Sub-accounts

_Create, get, list by external reference and delete sub-accounts, and invite users._

A sub-account is an isolated account under your organisation, with its own users, projects, resources and spend limit. Create one sub-account per end customer and store your own customer ID in `external_reference`. Sub-accounts are single level: a sub-account cannot have sub-accounts, and there is no reseller level below the partner.

| Status | Meaning |
| --- | --- |
| `active` | Users can sign in and launch resources |
| `limited` | The spend limit was reached; new launches are blocked, running resources keep running |
| `deleting` | Deletion in progress |

### Create a sub-account

`POST /sub-accounts`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | yes | Display name, usually the customer's company name |
| external_reference | string | no | Your customer ID, up to 64 characters, unique in the organisation |
| owner_email | string | yes | The customer's first user; receives an invite as sub-account owner |
| regions | array | no | Regions the sub-account may use; default is all |
| spend_limit | object | no | `monthly_amount` and `action` (see Spend limits) |

**Example request**

```json
{
  "name": "Marrow Robotics",
  "external_reference": "CUST-1042",
  "owner_email": "ops@marrowrobotics.example",
  "regions": [
    "us-central-1",
    "us-east-2"
  ]
}
```

**Example response**

```json
{
  "id": "sa_3VD81Q",
  "name": "Marrow Robotics",
  "external_reference": "CUST-1042",
  "status": "active",
  "regions": [
    "us-central-1",
    "us-east-2"
  ],
  "spend_limit": null,
  "owner_invitation": {
    "email": "ops@marrowrobotics.example",
    "status": "sent",
    "expires_at": "2026-11-10T09:30:00Z"
  },
  "console_url": "https://console.lumenforge.example/s/sa_3VD81Q",
  "created_at": "2026-11-03T09:30:00Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | external_reference_exists | A sub-account with this reference exists; its `id` is in the error |
| 400 | invalid_region | Unknown region |

### Get a sub-account

`GET /sub-accounts/{id}`

Returns the sub-account, its status, regions and spend limit. Usage and cost are not returned.

**Example response**

```json
{
  "id": "sa_3VD81Q",
  "name": "Marrow Robotics",
  "external_reference": "CUST-1042",
  "status": "active",
  "regions": [
    "us-central-1",
    "us-east-2"
  ],
  "spend_limit": {
    "monthly_amount": "5000.00",
    "action": "block_launches"
  },
  "users": 6,
  "created_at": "2026-11-03T09:30:00Z"
}
```

### List sub-accounts

`GET /sub-accounts`

Find a sub-account by your reference before creating it.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| external_reference | query | string | no | Exact match on your reference |
| status | query | string | no | Filter by status |
| limit | query | integer | no | Page size, max 100 |
| cursor | query | string | no | Cursor from the previous page |

**Example response**

```json
{
  "data": [
    {
      "id": "sa_3VD81Q",
      "name": "Marrow Robotics",
      "external_reference": "CUST-1042",
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Update a sub-account

`PATCH /sub-accounts/{id}`

Changes `name`, `external_reference` or `regions`.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | no | Display name |
| external_reference | string | no | Your customer ID |
| regions | array | no | Allowed regions |

### Invite a user

`POST /sub-accounts/{id}/invitations`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| email | string | yes | User's email |
| role | string | yes | `owner`, `member` or `viewer` |

**Example request**

```json
{
  "email": "ml-lead@marrowrobotics.example",
  "role": "member"
}
```

**Example response**

```json
{
  "email": "ml-lead@marrowrobotics.example",
  "role": "member",
  "status": "sent",
  "expires_at": "2026-11-10T10:02:00Z"
}
```

### Delete a sub-account

`DELETE /sub-accounts/{id}`

Deletes a sub-account with no running instances or endpoints. Volumes, snapshots and buckets are deleted with it after 72 hours. Usage until deletion appears in the organisation's usage and in the cost report of that month.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| force | query | boolean | no | `true` stops and deletes running resources first |

**Example response**

```json
{
  "id": "sa_3VD81Q",
  "status": "deleting"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | resources_running | Instances or endpoints are running; stop them or use `force=true` |

> **Note:** The API cannot launch, stop or resize instances, endpoints or volumes in a sub-account. Those are created by the sub-account's users in the console or with the `lf` tool.

## 4. Spend limits

_Optional monthly spend limit per sub-account._

A spend limit caps the estimated monthly charges of a sub-account at list price less your partner discount. Lumenforge evaluates it hourly. Owners of the organisation and of the sub-account are emailed at 80% and 100% of the limit. The current spend of a sub-account is not returned by the API.

| Action | When the limit is reached |
| --- | --- |
| `notify` | Email only |
| `block_launches` | Status becomes `limited`; new instances, replicas and volumes cannot be created; running resources keep running |
| `stop_compute` | Status becomes `limited` and running instances and endpoint replicas are stopped; storage is kept |

### Set the spend limit

`PUT /sub-accounts/{id}/spend-limit`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| monthly_amount | string | yes | Decimal amount in the organisation currency |
| action | string | yes | `notify`, `block_launches` or `stop_compute` |

**Example request**

```json
{
  "monthly_amount": "5000.00",
  "action": "block_launches"
}
```

**Example response**

```json
{
  "sub_account_id": "sa_3VD81Q",
  "monthly_amount": "5000.00",
  "currency": "USD",
  "action": "block_launches",
  "resets_on": "2026-12-01"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | invalid_amount | Amount must be greater than zero |

### Remove the spend limit

`DELETE /sub-accounts/{id}/spend-limit`

Removes the limit; a `limited` sub-account becomes `active` again.

## 5. Catalog

_SKUs with units and list prices._

The catalog lists every SKU that can appear in usage, invoices and the cost report, with its unit and list price. There are no plans, editions or add-ons: every SKU is charged by usage. Your partner discount is applied on the invoice and is shown in `GET /organization`.

### List SKUs

`GET /skus`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| product | query | string | no | `gpu_instances`, `inference_endpoints`, `block_storage`, `object_storage` or `network` |
| region | query | string | no | Only SKUs available in a region |

**Example response**

```json
{
  "data": [
    {
      "sku": "LF-GPU-BLAZE80",
      "name": "On-demand GPU, Blaze 80 GB",
      "product": "gpu_instances",
      "unit": "gpu_hour",
      "billing_increment": "second",
      "minimum_billed": "60 seconds",
      "list_price": "2.490000",
      "currency": "USD",
      "regions": [
        "us-central-1",
        "us-east-2",
        "eu-north-1",
        "eu-west-1"
      ],
      "status": "available"
    },
    {
      "sku": "LF-BLK-NVME",
      "name": "Block Storage, NVMe",
      "product": "block_storage",
      "unit": "gb_month",
      "billing_increment": "hour",
      "minimum_billed": null,
      "list_price": "0.100000",
      "currency": "USD",
      "regions": [
        "us-central-1",
        "us-east-2",
        "eu-north-1",
        "eu-west-1"
      ],
      "status": "available"
    }
  ],
  "next_cursor": "c_2"
}
```

### Get a SKU

`GET /skus/{sku}`

**Example response**

```json
{
  "sku": "LF-NET-EGRESS",
  "name": "Data transfer out to the internet",
  "product": "network",
  "unit": "gb",
  "billing_increment": "byte",
  "list_price": "0.040000",
  "currency": "USD",
  "status": "available"
}
```

| SKU | Unit | List price (USD) |
| --- | --- | --- |
| `LF-GPU-SPARK24` | `gpu_hour` | 0.79 |
| `LF-GPU-EMBER48` | `gpu_hour` | 1.29 |
| `LF-GPU-BLAZE80` | `gpu_hour` | 2.49 |
| `LF-GPU-BLAZE80-X8` | `gpu_hour` | 2.39 |
| `LF-GPU-NOVA141` | `gpu_hour` | 3.79 |
| `LF-INF-SPARK24` | `gpu_hour` | 0.89 |
| `LF-INF-EMBER48` | `gpu_hour` | 1.45 |
| `LF-INF-BLAZE80` | `gpu_hour` | 2.79 |
| `LF-BLK-NVME` | `gb_month` | 0.10 |
| `LF-BLK-SNAP` | `gb_month` | 0.05 |
| `LF-OBJ-STD` | `gb_month` | 0.018 |
| `LF-NET-EGRESS` | `gb` | 0.04 |

Price changes are announced by email to organisation owners 30 days before they take effect, always on the first day of a month.

## 6. Usage

_Daily usage by SKU for the whole organisation._

Usage is reported for the whole organisation, by UTC day and SKU, including the usage of every sub-account. Usage and cost are not broken down by sub-account in the API. Usage is reported at the organisation level. Per sub-account cost is available in the monthly cost report.

Usage for a day is available within 6 hours after the end of the day and can change until the month is closed on the 2nd day of the following month. `amount` is calculated at your price (list price less partner discount).

### Get organisation usage

`GET /usage`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| start_date | query | string | yes | First day, `YYYY-MM-DD` |
| end_date | query | string | yes | Last day, inclusive; at most 93 days after `start_date` |
| sku | query | string | no | One SKU |
| granularity | query | string | no | `day` (default) or `month` |

**Example response**

```json
{
  "organization_id": "org_7HQ2M",
  "currency": "USD",
  "granularity": "day",
  "data": [
    {
      "date": "2026-11-02",
      "sku": "LF-GPU-BLAZE80",
      "quantity": "38.416667",
      "unit": "gpu_hour",
      "unit_price": "2.241000",
      "amount": "86.09",
      "final": false
    },
    {
      "date": "2026-11-02",
      "sku": "LF-OBJ-STD",
      "quantity": "171.341000",
      "unit": "gb_month",
      "unit_price": "0.016200",
      "amount": "2.78",
      "final": false
    }
  ],
  "next_cursor": null
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | unsupported_filter | A `sub_account_id` or `project` filter was sent; usage is reported at the organisation level only |
| 400 | range_too_long | More than 93 days requested |

## 7. Invoices

_Monthly invoices of the organisation, with totals and PDF link._

Lumenforge issues one invoice per month to the organisation on the 3rd day of the month, for the previous month's usage, billed in arrears for actual usage. Invoices cover the organisation as a whole; they carry lines per SKU, not per sub-account.

### List invoices

`GET /invoices`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| period | query | string | no | `YYYY-MM` |
| status | query | string | no | `open`, `paid` or `overdue` |

**Example response**

```json
{
  "data": [
    {
      "id": "inv_2026_10_7HQ2M",
      "period": "2026-10",
      "issue_date": "2026-11-03",
      "due_date": "2026-12-03",
      "status": "open",
      "subtotal": "52914.33",
      "discount": "5291.43",
      "tax": "0.00",
      "total": "47622.90",
      "currency": "USD",
      "pdf_url": "https://console.lumenforge.example/billing/invoices/inv_2026_10_7HQ2M.pdf"
    }
  ],
  "next_cursor": null
}
```

### Get an invoice

`GET /invoices/{id}`

Returns the invoice with its lines per SKU for the whole organisation.

**Example response**

```json
{
  "id": "inv_2026_10_7HQ2M",
  "period": "2026-10",
  "status": "open",
  "currency": "USD",
  "lines": [
    {
      "id": "inv_line_01",
      "sku": "LF-GPU-BLAZE80",
      "description": "On-demand GPU, Blaze 80 GB",
      "quantity": "9120.482500",
      "unit": "gpu_hour",
      "list_price": "2.490000",
      "amount": "22710.00"
    }
  ],
  "subtotal": "52914.33",
  "discount": "5291.43",
  "tax": "0.00",
  "total": "47622.90"
}
```

> **Note:** Invoices have no sub-account lines. To bill your customers, use the monthly sub-account cost report: its total equals the invoice subtotal less discount.

## 8. Monthly sub-account cost report

_CSV with one row per sub-account per SKU, downloaded from the console after month close._

The sub-account cost report is the only source of cost per sub-account. It is a CSV file with **one row per sub-account per SKU** for one calendar month, at your price. Download it from the partner console in Billing → Reports → Sub-account cost report. The report is not available through the API, by email or by SFTP.

### Availability

- The report for a month is available after month close, on the 3rd day of the following month, together with the invoice. Organisation owners and users with the `billing` role are emailed when it is ready.
- Reports are kept for 24 months.
- If an invoice is corrected, a new version of the report is published and `report_version` is increased; the new version replaces the old one.
- File name: `lumenforge_cost_report_<organization_id>_<YYYY-MM>_v<report_version>.csv`, for example `lumenforge_cost_report_org_7HQ2M_2026-10_v1.csv`.

### Format

UTF-8 without byte order mark, comma-separated as defined in RFC 4180, header row first, LF line endings, decimal point `.`. Usage in the organisation's own projects (outside any sub-account) appears with an empty `sub_account_id` and the name `Organisation projects`.

| # | Column | Type | Description |
| --- | --- | --- | --- |
| 1 | `period` | string | Month, `YYYY-MM` |
| 2 | `period_start` | date | First day of the month |
| 3 | `period_end` | date | Last day of the month |
| 4 | `organization_id` | string | Your organisation ID |
| 5 | `sub_account_id` | string | Sub-account ID; empty for the organisation's own projects |
| 6 | `external_reference` | string | The sub-account's `external_reference`; empty if none was set |
| 7 | `sub_account_name` | string | Sub-account name at month close |
| 8 | `sku` | string | SKU (see Catalog) |
| 9 | `sku_description` | string | SKU name |
| 10 | `quantity` | decimal(18,6) | Quantity in `unit`, summed over the month |
| 11 | `unit` | enum | `gpu_hour`, `gb_month` or `gb` |
| 12 | `unit_price` | decimal(18,6) | Your price: list price less partner discount |
| 13 | `amount` | decimal(18,2) | `quantity` x `unit_price`, rounded to 2 decimals |
| 14 | `currency` | string | Organisation currency, ISO 4217 |
| 15 | `report_version` | integer | 1 for the first version, increased with every correction |

### Sample

```csv
period,period_start,period_end,organization_id,sub_account_id,external_reference,sub_account_name,sku,sku_description,quantity,unit,unit_price,amount,currency,report_version
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_3VD81Q,CUST-1042,Marrow Robotics,LF-GPU-BLAZE80,"On-demand GPU, Blaze 80 GB",412.355278,gpu_hour,2.241000,924.09,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_3VD81Q,CUST-1042,Marrow Robotics,LF-BLK-NVME,"Block Storage, NVMe",2048.000000,gb_month,0.090000,184.32,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_3VD81Q,CUST-1042,Marrow Robotics,LF-NET-EGRESS,"Data transfer out to the internet",318.442000,gb,0.036000,11.46,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_8KW27C,CUST-1077,Solent Vision Labs,LF-GPU-SPARK24,"On-demand GPU, Spark 24 GB",1290.004722,gpu_hour,0.711000,917.19,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_8KW27C,CUST-1077,Solent Vision Labs,LF-INF-EMBER48,"Inference Endpoints, Ember 48 GB",744.000000,gpu_hour,1.305000,970.92,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_8KW27C,CUST-1077,Solent Vision Labs,LF-OBJ-STD,"Object Storage, Standard",5120.250000,gb_month,0.016200,82.95,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,sa_5PT9XN,CUST-1101,Quillon Analytics,LF-GPU-BLAZE80-X8,"On-demand GPU, Blaze 80 GB, 8-GPU node",96.000000,gpu_hour,2.151000,206.50,USD,1
2026-10,2026-10-01,2026-10-31,org_7HQ2M,,,Organisation projects,LF-GPU-SPARK24,"On-demand GPU, Spark 24 GB",12.500000,gpu_hour,0.711000,8.89,USD,1
```

### Reconciliation

- The sum of `amount` over all rows equals the invoice `subtotal` less `discount` for the same period, before tax.
- Sub-accounts deleted during the month appear with their usage until deletion.
- The report has no tiering, minimums or add-on rows: every row is usage of one SKU at one unit price.

---

© 2026 Lumenforge Compute, Inc.. Partner API support: partners@lumenforge.example.
