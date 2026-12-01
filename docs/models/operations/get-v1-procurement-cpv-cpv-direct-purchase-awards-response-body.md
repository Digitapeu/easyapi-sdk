# GetV1ProcurementCpvCpvDirectPurchaseAwardsResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvDirectPurchaseAwardsResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvDirectPurchaseAwardsResponseBody = {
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
};
```

## Fields

| Field                                                                                                                                          | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                                         | [operations.GetV1ProcurementCpvCpvDirectPurchaseAwardsData](../../models/operations/get-v1-procurement-cpv-cpv-direct-purchase-awards-data.md) | :heavy_check_mark:                                                                                                                             | N/A                                                                                                                                            |