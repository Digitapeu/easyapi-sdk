# GetV1ProcurementTendersResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementTendersResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersResponseBody = {
  data: {
    items: [],
    nextCursor: "<value>",
    readContext: {
      asOf: new Date("2024-07-27T05:00:23.438Z"),
      coverage: "unknown",
    },
  },
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `data`                                                                                               | [operations.GetV1ProcurementTendersData](../../models/operations/get-v1-procurement-tenders-data.md) | :heavy_check_mark:                                                                                   | N/A                                                                                                  |