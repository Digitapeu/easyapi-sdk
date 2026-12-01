# GetV1ProcurementTendersData

## Example Usage

```typescript
import { GetV1ProcurementTendersData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersData = {
  items: [],
  nextCursor: "<value>",
  readContext: {
    asOf: new Date("2024-07-27T05:00:23.438Z"),
    coverage: "unknown",
  },
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `items`                                                                                                             | [operations.GetV1ProcurementTendersItem](../../models/operations/get-v1-procurement-tenders-item.md)[]              | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `nextCursor`                                                                                                        | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `readContext`                                                                                                       | [operations.GetV1ProcurementTendersReadContext](../../models/operations/get-v1-procurement-tenders-read-context.md) | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |