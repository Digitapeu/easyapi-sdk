# GetV1ProcurementCpvCpvDirectPurchaseAwardsData

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvDirectPurchaseAwardsData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvDirectPurchaseAwardsData = {
  cpv: "<value>",
  total: 250330,
  rows: [
    {
      recordId: "<id>",
      directPurchaseNumber: "<value>",
      authorityCui: "<value>",
      authorityName: "<value>",
      supplierCui: "<value>",
      supplierName: "<value>",
      cpvCode: "<value>",
      cpvLabel: "<value>",
      publishDate: "<value>",
      valueRon: 1618.8,
      currency: "Syrian Pound",
      sourceLayer: "<value>",
      sourceLabel: "<value>",
      sourceUrl: "https://untimely-council.info/",
      catalogItems: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
    },
  ],
  pagination: {
    total: 393267,
    limit: 229972,
    offset: 603740,
    returned: 987730,
    hasMore: true,
  },
  freshness: {
    layers: [],
  },
};
```

## Fields

| Field                                                                                                                                                      | Type                                                                                                                                                       | Required                                                                                                                                                   | Description                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cpv`                                                                                                                                                      | *string*                                                                                                                                                   | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |
| `total`                                                                                                                                                    | *number*                                                                                                                                                   | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |
| `rows`                                                                                                                                                     | [operations.GetV1ProcurementCpvCpvDirectPurchaseAwardsRow](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchase-awards-row.md)[]             | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |
| `pagination`                                                                                                                                               | [operations.GetV1ProcurementCpvCpvDirectPurchaseAwardsPagination](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchase-awards-pagination.md) | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |
| `freshness`                                                                                                                                                | [operations.GetV1ProcurementCpvCpvDirectPurchaseAwardsFreshness](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchase-awards-freshness.md)   | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |
| `source`                                                                                                                                                   | *string*                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                         | N/A                                                                                                                                                        |
| `sourceUrl`                                                                                                                                                | *string*                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                         | N/A                                                                                                                                                        |