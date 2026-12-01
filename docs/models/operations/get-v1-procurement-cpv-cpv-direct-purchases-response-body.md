# GetV1ProcurementCpvCpvDirectPurchasesResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvDirectPurchasesResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvDirectPurchasesResponseBody = {
  data: {
    cpv: "<value>",
    total: 690552,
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
  },
};
```

## Fields

| Field                                                                                                                               | Type                                                                                                                                | Required                                                                                                                            | Description                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                              | [operations.GetV1ProcurementCpvCpvDirectPurchasesData](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchases-data.md) | :heavy_check_mark:                                                                                                                  | N/A                                                                                                                                 |