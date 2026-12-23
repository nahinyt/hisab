# Invoice sender — payload format

`POST <API URL>` · `Content-Type: application/json` · `Authorization: Bearer <API key>`

## PENDING

```json
{
  "phone": "01768046686",
  "name": "Rana",
  "address": "Dimla, Nilphamari",
  "cod_amount": 2510,
  "invoice_id": "P25276",
  "order_status": "PENDING",
  "skus": ["RPCB-8x10", "DLCB-6x8-WHT"]
}
```

## SHIPPED / RTS: Steadfast

```json
{
  "phone": "01768046686",
  "name": "Rana",
  "address": "Dimla, Nilphamari",
  "cod_amount": 2510,
  "invoice_id": "P25276",
  "order_status": "SHIPPED",
  "courier": "steadfast",
  "tracking_id": "SFR261112ST9854868BD",
  "consignment_id": "320078688",
  "tracking_link": "https://steadfast.com.bd/tl/l-EL5iuA55t4I3xLSF7I-R2o7ohtELJv",
  "rider_name": "Rahat hosen",
  "rider_phone": "01607601349",
  "skus": ["RPCB-8x10", "DLCB-6x8-WHT"]
}
```

## SHIPPED / RTS: Pathao

```json
{
  "phone": "01813053530",
  "name": "পারভিন আক্তার",
  "address": "আশুলিয়া, সাভার, ঢাকা",
  "cod_amount": 699,
  "invoice_id": "P25152",
  "order_status": "RTS",
  "courier": "pathao",
  "consignment_id": "DP111126QL5GAV",
  "tracking_link": "https://merchant.pathao.com/tracking?consignment_id=DP111126QL5GAV&phone=01813053530",
  "rider_name": null,
  "rider_phone": null,
  "skus": ["RPCB-12x16", "RPCB-14x18", "MRK15"]
}
```

## SHIPPED / RTS: other couriers (e.g. "Others" delivery method)

```json
{
  "phone": "01711778824",
  "name": "Zahid Noman",
  "address": "Bashundhara R/A, Dhaka",
  "cod_amount": 805,
  "invoice_id": "P25197",
  "order_status": "SHIPPED",
  "courier": "others",
  "tracking_link": null,
  "rider_name": null,
  "rider_phone": null,
  "skus": ["BBWP", "PB-BOX-12X8X4-3PLY", "RPCB-12x16", "PK-MS"]
}
```

## Fields

| Field | Type | When | Notes |
|---|---|---|---|
| `phone` | string | always | `01XXXXXXXXX` (11 digits) |
| `name` | string | always | |
| `address` | string | always | |
| `cod_amount` | number | always | grand total − advance |
| `invoice_id` | string | always | Ecom Drive invoice number |
| `order_status` | `"PENDING"` \| `"SHIPPED"` \| `"RTS"` | always | |
| `courier` | `"steadfast"` \| `"pathao"` \| other (lower-case) | Shipped / RTS only | |
| `tracking_id` | string \| null | Steadfast only | `SFR…` tracking code |
| `consignment_id` | string \| null | Steadfast and Pathao | Steadfast: numeric. Pathao: `DP…` |
| `tracking_link` | string \| null | Shipped / RTS only | Same link the Ecom Drive order list shows. Steadfast: `https://steadfast.com.bd/tl/<publicTrackingToken>` (falls back to `/t/<tracking_id>` if there's no token). Pathao: `https://merchant.pathao.com/tracking?consignment_id=<id>&phone=<phone>`. `null` when the courier ID is missing |
| `rider_name` | string \| null | Shipped / RTS only | Courier rider (delivery man) name from Ecom Drive (`listCouriers.<courier>.riderName`, Steadfast or Pathao). `null` until the courier assigns a rider |
| `rider_phone` | string \| null | Shipped / RTS only | Rider phone, `01XXXXXXXXX` when it parses, else as Ecom Drive gives it. `null` until assigned |
| `skus` | string[] | always (Pending, Shipped, RTS) | Every product SKU in the parcel (`order.lines[].sku`), in order, each listed once. `[]` if none |

## How often an invoice is sent

- Once per `order_status`: PENDING, SHIPPED and RTS each go out once.
- SHIPPED goes out again when `rider_phone` arrives after the first SHIPPED send, and again if the number changes. The same number is never re-sent. The body is the full SHIPPED payload, with `rider_name` / `rider_phone` filled in.
- So the receiver must accept a repeated `invoice_id` + `"SHIPPED"` and update the rider fields, not discard it as a duplicate.

The receiver should treat `null` as "not available yet". The response contract (200 + `matched_orders`, 409, 404, …) is unchanged.
