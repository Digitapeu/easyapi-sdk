# GetV1ProcurementCompanyCuiDirectPurchaseAwardsData

## Example Usage

```typescript
import { GetV1ProcurementCompanyCuiDirectPurchaseAwardsData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCompanyCuiDirectPurchaseAwardsData = {
  total: 566512,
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
};
```

## Fields

| Field                                                                                                                                                              | Type                                                                                                                                                               | Required                                                                                                                                                           | Description                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `total`                                                                                                                                                            | *number*                                                                                                                                                           | :heavy_check_mark:                                                                                                                                                 | N/A                                                                                                                                                                |
| `rows`                                                                                                                                                             | [operations.GetV1ProcurementCompanyCuiDirectPurchaseAwardsRow](../../models/operations/get-v1-procurement-company-cui-direct-purchase-awards-row.md)[]             | :heavy_check_mark:                                                                                                                                                 | N/A                                                                                                                                                                |
| `pagination`                                                                                                                                                       | [operations.GetV1ProcurementCompanyCuiDirectPurchaseAwardsPagination](../../models/operations/get-v1-procurement-company-cui-direct-purchase-awards-pagination.md) | :heavy_check_mark:                                                                                                                                                 | N/A                                                                                                                                                                |
| `freshness`                                                                                                                                                        | [operations.GetV1ProcurementCompanyCuiDirectPurchaseAwardsFreshness](../../models/operations/get-v1-procurement-company-cui-direct-purchase-awards-freshness.md)   | :heavy_check_mark:                                                                                                                                                 | N/A                                                                                                                                                                |
| `source`                                                                                                                                                           | *string*                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `sourceUrl`                                                                                                                                                        | *string*                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |