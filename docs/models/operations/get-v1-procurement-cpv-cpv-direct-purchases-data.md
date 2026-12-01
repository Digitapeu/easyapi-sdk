# GetV1ProcurementCpvCpvDirectPurchasesData

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvDirectPurchasesData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvDirectPurchasesData = {
  cpv: "<value>",
  total: 961710,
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
      valueRon: 1014.2,
      currency: "Barbados Dollar",
      sourceLayer: "<value>",
      sourceLabel: "<value>",
      sourceUrl: "https://teeming-obligation.com/",
      catalogItems: [],
    },
  ],
  pagination: {
    total: 912385,
    limit: 823235,
    offset: 716547,
    returned: 81746,
    hasMore: false,
  },
  freshness: {
    layers: [
      {
        sourceLayer: "<value>",
        sourceLabel: "<value>",
        rowCount: 155563,
        latestDate: "<value>",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                                           | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `cpv`                                                                                                                                           | *string*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | N/A                                                                                                                                             |
| `total`                                                                                                                                         | *number*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | N/A                                                                                                                                             |
| `rows`                                                                                                                                          | [operations.GetV1ProcurementCpvCpvDirectPurchasesRow](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchases-row.md)[]             | :heavy_check_mark:                                                                                                                              | N/A                                                                                                                                             |
| `pagination`                                                                                                                                    | [operations.GetV1ProcurementCpvCpvDirectPurchasesPagination](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchases-pagination.md) | :heavy_check_mark:                                                                                                                              | N/A                                                                                                                                             |
| `freshness`                                                                                                                                     | [operations.GetV1ProcurementCpvCpvDirectPurchasesFreshness](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchases-freshness.md)   | :heavy_check_mark:                                                                                                                              | N/A                                                                                                                                             |
| `source`                                                                                                                                        | *string*                                                                                                                                        | :heavy_minus_sign:                                                                                                                              | N/A                                                                                                                                             |
| `sourceUrl`                                                                                                                                     | *string*                                                                                                                                        | :heavy_minus_sign:                                                                                                                              | N/A                                                                                                                                             |