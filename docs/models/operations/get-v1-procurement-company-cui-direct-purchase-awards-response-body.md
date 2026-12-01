# GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCompanyCuiDirectPurchaseAwardsResponseBody = {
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
};
```

## Fields

| Field                                                                                                                                                  | Type                                                                                                                                                   | Required                                                                                                                                               | Description                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `data`                                                                                                                                                 | [operations.GetV1ProcurementCompanyCuiDirectPurchaseAwardsData](../../models/operations/get-v1-procurement-company-cui-direct-purchase-awards-data.md) | :heavy_check_mark:                                                                                                                                     | N/A                                                                                                                                                    |