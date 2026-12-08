# MCP tools (4Seller inventory)

Verified against the live endpoint on 2026-12-08 (core inventory tools re-checked 2026-12-03;
the 3PF tools verified 2026-12-08). The live schema and responses remain
authoritative; re-verify after server changes.

## `list_stores`

No parameters. Returns a bare array (no `total`/`records` envelope).

| Field | Meaning |
|---|---|
| `erpShopId` | Shop ID inside 4Seller |
| `shopName` | Seller-defined display name |
| `platform` / `platformName` | Platform code and display name |
| `site` | Site code; may be empty for single-site platforms |
| `authStatus` | `1` = authorized; any other value = authorization missing or expired |
| `supportPublish` | `true` = the shop can receive listing drafts |

## `list_inventory`

### Parameters

| Param | Type | Required | Default / limit | Note |
|---|---|---|---|---|
| `warehouseId` | integer | no | all warehouses | **Works**; verified to filter `total` |
| `availableMin` / `availableMax` | integer | no | — | **Works**; verified (`availableMin=1` dropped zero-stock rows) |
| `onHandMin` / `onHandMax` | integer | no | — | Quantity range on on-hand |
| `pageCurrent` | integer | no | `1` | 1-based |
| `pageSize` | integer | no | `20`, max `100` | Request ≥ 100 explicitly when scanning |
| `sku` | string | no | — | **Works**: exact match on the merchant SKU code, resolved to the internal ID server-side |
| `skuIdList` | array of integers | no | max 100 ids | **Works** (verified 2026-12-03); >100 ids is rejected |

**Fixed 2026-12-03** (it was a verified limitation on 2026-11-25): `skuIdList` now filters on the
server. `{"skuIdList":[87474270311]}` returned `total: 1` where the unfiltered call returned
`5413`; unknown ids are ignored without breaking the rest of the list; more than 100 ids fails
with `skuIdList size must not exceed 100`.

**`sku` vs `skuIdList`.** `sku` takes one merchant code and resolves it to the internal id
server-side — use it when you have a single code, e.g. `{"sku": "test--23322338"}` → `total: 1`.
`skuIdList` takes up to 100 internal `skuId` values — use it when you already hold ids (for example
from an earlier `list_inventory` page) and want one call for several SKUs. Both verified
2026-12-03.

### Returns

```json
{
  "pageCurrent": 1,
  "pageSize": 100,
  "total": 5407,
  "records": [ { ... } ]
}
```

One record per SKU × warehouse × location:

| Field | Meaning | Pitfall |
|---|---|---|
| `sku` | Merchant SKU code | Lookup only — not a filter parameter |
| `skuId` | Internal numeric ID | Part of the record key; filter on it client-side |
| `productName`, `image` | Display data | — |
| `warehouseId`, `warehouseName` | Warehouse | IDs are tenant-specific |
| `locationId`, `locationName` | Stock location | Required for adjustments |
| `availableQty` | Sellable now | The only "can I sell" number |
| `onHandQty` | Physical on hand incl. committed | Never present as sellable |
| `reservedQty`, `transferReservedQty`, `lockedQty` | Already excluded from `availableQty` | Do not subtract again |
| `incomingQty`, `inTransferQty` | Expected inbound / in-flight transfer | Not stock yet |
| `safetyStockQty` | Configured floor | Absent ≠ 0 |

Rows repeat across pages: de-duplicate on `skuId + warehouseId + locationId` before aggregating,
and treat a conflicting duplicate as a data problem rather than an average.

## `list_inventory_flows`

### Parameters

| Param | Type | Required | Note |
|---|---|---|---|
| `startTime` | string | **yes** | `yyyy-MM-dd` or `yyyy-MM-dd HH:mm:ss` |
| `endTime` | string | **yes** | same format; keep each query ≤ 92 days |
| `warehouseId` | integer | no | **Works** (verified) |
| `businessType` | string | no | **Works** (verified) — see values below |
| `changeType` | string | no | **Works** (verified) — see values below |
| `referenceNumber` | string | no | Fuzzy match on the related document number |
| `pageCurrent` / `pageSize` | integer | no | `1` / `20`, max `100` |
| `sku` | string | no | Exact merchant SKU code; **works** (resolves the internal ID) |
| `skuIdList` | array | no | max 100 — **works**, filters on the server (verified 2026-12-03) |

### Observed values (broader than the declared enum)

| Field | Values seen | Declared in schema (incomplete) |
|---|---|---|
| `businessType` | `sync_3pf_inventory`, `order`, `mcp_add_inventory_manually`, `mcp_adjust_inventory` | `add_inventory_manually`, `adjust_inventory`, `order` |
| `changeType` | `add`, `deduction`, `take_up` | `add`, `deduction` |

Treat these lists as examples, not a closed set, and read the live response before mapping.

### Returns

Same envelope (`pageCurrent`, `pageSize`, `total`, `records`). Each row:

| Field | Meaning |
|---|---|
| `flowId` | Movement ID |
| `businessType` / `businessTypeName` | Machine code and display name of the action |
| `changeType` | `add` / `deduction` / `take_up` |
| `oldAvailableQty` / `newAvailableQty` | Available before / after |
| `oldOnHandQty` / `newOnHandQty` | On-hand before / after |
| `onHandChangeQty` | Signed difference applied |
| `oldAverageCost` / `newAverageCost` | Cost basis before / after |
| `referenceNumber` | Related order or document number |
| `sku`, `skuId`, `productName`, `image` | Product identity |
| `warehouseId`, `warehouseName`, `locationId`, `locationName` | Where it happened |
| `createTime` | ISO-8601 with UTC offset (input uses date-only format) |

## `adjust_inventory`

### Parameters

| Param | Type | Required | Note |
|---|---|---|---|
| `skuId` | integer | **yes** | Internal SKU ID |
| `warehouseId` | integer | **yes** | Warehouse |
| `locationId` | integer | **yes** | From `list_inventory`; required when a SKU spans locations |
| `mode` | string | **yes** | `increase` or `set` |
| `qty` | integer | **yes** | `increase` needs `> 0`; `set` needs `>= 0` |
| `expectedCurrent` | integer | no (strongly recommended) | Current `onHandQty`; a mismatch rejects the call, preventing overwrites |
| `safetyStock` | integer | no | Safety-stock value applied with the change |

### Behaviour

- One call changes one SKU record; run several SKUs separately.
- Composite/bundle SKUs are rejected.
- A successful write creates a `flow` record and may synchronize to sales platforms
  asynchronously — 4Seller success does not prove platform state.
- Response body not exercised in this verification (read-only checks only): read the live
  response before depending on its fields.

## `list_third_party_warehouses`

Lists third-party (3PF) warehouse authorizations: one record per authorized platform/shop, each
carrying its warehouse list. **The record-level `platform` is the warehouse type** (JIFENG /
GOODCANG / SHOPIFY / AMAZON_FBA / WALMART_WFS …) — there is no separate `warehouseType` field
(verified 2026-12-08).

### Parameters

| Param | Type | Required | Note |
|---|---|---|---|
| `platform` | string | no | Case-insensitive, e.g. `JIFENG` / `GOODCANG` / `SHOPIFY` / `AMAZON_FBA` / `WALMART_WFS` |
| `warehouseName` | string | no | Fuzzy match on the ERP warehouse name; combines with `platform` |
| `pageCurrent` / `pageSize` | integer | no | `1` / `20`, max `100` |

### Returns

Envelope (`records`, `total`, `pageSize`, `pageCurrent`). Each record:

| Field | Meaning |
|---|---|
| `authId` | Authorization id — pass it to the inventory tool |
| `platform` | Platform, i.e. the warehouse type |
| `shopName`, `shopId` | Shop identity |
| `syncSwitch` | Sync switch value; `1` reads as "on" but the flag was **not** behaviourally verified |
| `syncProductStatus` | Product-sync switch; same caveat as `syncSwitch` |
| `warehouses[]` | `warehouseId`, `warehouseName`, `country`, `city` |

Verified 2026-12-08 on the test account: 9 records (JIFENG 4, SHOPIFY 3, AMAZON_FBA 2);
GOODCANG and WALMART_WFS returned 0 because that account has no authorization there.

## `list_third_party_warehouse_inventory`

Reads stock held in a third-party warehouse. These numbers come from the platform sync, **not**
from 4Seller's own inventory records, so they carry different fields and a different snapshot time.

### Parameters

| Param | Type | Required | Note |
|---|---|---|---|
| `platform` | string | **yes** | From `list_third_party_warehouses` |
| `authId` | integer | no | Narrow to one authorization |
| `shopId` | integer | no | Narrow to one shop/account |
| `warehouseId` | integer | no | From `warehouses[].warehouseId` |
| `warehouseName` | string | no | Fuzzy match; can be combined with `sku` |
| `sku` | string | no | **Fuzzy** match — unlike `list_inventory.sku`, which is exact |
| `pageCurrent` / `pageSize` | integer | no | `1` / `20`, max `100` |

### Returns

Same envelope. Each row:

| Field | Meaning |
|---|---|
| `inventoryId` | 3PF inventory record id |
| `thirdPartyWarehouseId` | Warehouse id inside the platform |
| `warehouseId`, `platform`, `shopName`, `serviceSite` | Which warehouse / shop / site |
| `sku`, `skuId`, `msku`, `fnsku` | Identifiers (`fnsku` is the platform-side id, e.g. a Shopify inventory-item URI) |
| `productName` | Product title |
| `onHandQty`, `availableQty`, `reservedQty` | Core quantities |
| `warehouseReservedQty` | Reserved inside the platform warehouse — not present on `list_inventory` |
| `onWayQty`, `pendingQty`, `unavailableQty`, `freezeQty` | Inbound / pending / blocked / frozen |
| `erpReservedQty` | Reserved by 4Seller orders |
| `realAvailableQty` | Platform-side sellable number |
| `lastSyncTime` | When the platform snapshot was taken |

**Never merge these numbers with `list_inventory` rows.** They are two sources; report which one
you used and attach `lastSyncTime`.

## Verified behaviours worth remembering

1. `sku` filters by merchant code and `skuIdList` filters by internal id — both **work** on
   `list_inventory` and `list_inventory_flows` (re-verified 2026-12-03; `skuIdList` used to be
   ignored, so older notes may still claim it is broken). Max 100 ids per call.
2. `pageSize` defaults to 20; always ask for 100 when scanning, and page until `page * pageSize >= total`.
3. Empty result = no record under the filters, never zero stock.
4. All values are a snapshot; platform back offices remain authoritative.
5. `list_third_party_warehouses.platform` **is** the warehouse type (JIFENG / GOODCANG /
   SHOPIFY / AMAZON_FBA / WALMART_WFS). No `warehouseType` field exists on the warehouse list
   (checked 2026-12-08 across 5 platforms). 3PF stock and ERP stock are separate numbers —
   never sum them.
