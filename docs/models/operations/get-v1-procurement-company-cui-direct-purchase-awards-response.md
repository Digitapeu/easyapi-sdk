# GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponse

## Example Usage

```typescript
import { GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    data: {
      total: 41898,
      rows: [],
      pagination: {
        total: 239653,
        limit: 794432,
        offset: 634647,
        returned: 964488,
        hasMore: false,
      },
      freshness: {
        layers: [],
      },
    },
  },
};
```

## Fields

| Field                                                                                                                                                                   | Type                                                                                                                                                                    | Required                                                                                                                                                                | Description                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                                               | Record<string, *string*[]>                                                                                                                                              | :heavy_check_mark:                                                                                                                                                      | N/A                                                                                                                                                                     |
| `result`                                                                                                                                                                | [operations.GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponseBody](../../models/operations/get-v1-procurement-company-cui-direct-purchase-awards-response-body.md) | :heavy_check_mark:                                                                                                                                                      | N/A                                                                                                                                                                     |