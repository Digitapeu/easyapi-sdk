# GetV1ProcurementCpvCpvDirectPurchaseAwardsResponse

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvDirectPurchaseAwardsResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvDirectPurchaseAwardsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    data: {
      cpv: "<value>",
      total: 44212,
      rows: [],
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
    },
  },
};
```

## Fields

| Field                                                                                                                                                           | Type                                                                                                                                                            | Required                                                                                                                                                        | Description                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                                       | Record<string, *string*[]>                                                                                                                                      | :heavy_check_mark:                                                                                                                                              | N/A                                                                                                                                                             |
| `result`                                                                                                                                                        | [operations.GetV1ProcurementCpvCpvDirectPurchaseAwardsResponseBody](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchase-awards-response-body.md) | :heavy_check_mark:                                                                                                                                              | N/A                                                                                                                                                             |