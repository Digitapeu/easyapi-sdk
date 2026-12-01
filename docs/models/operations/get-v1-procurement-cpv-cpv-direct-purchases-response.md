# GetV1ProcurementCpvCpvDirectPurchasesResponse

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvDirectPurchasesResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvDirectPurchasesResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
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
  },
};
```

## Fields

| Field                                                                                                                                                | Type                                                                                                                                                 | Required                                                                                                                                             | Description                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                            | Record<string, *string*[]>                                                                                                                           | :heavy_check_mark:                                                                                                                                   | N/A                                                                                                                                                  |
| `result`                                                                                                                                             | [operations.GetV1ProcurementCpvCpvDirectPurchasesResponseBody](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchases-response-body.md) | :heavy_check_mark:                                                                                                                                   | N/A                                                                                                                                                  |