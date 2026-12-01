# GetV1ProcurementTendersResponse

## Example Usage

```typescript
import { GetV1ProcurementTendersResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    data: {
      items: [],
      nextCursor: "<value>",
      readContext: {
        asOf: new Date("2024-07-27T05:00:23.438Z"),
        coverage: "unknown",
      },
    },
  },
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                             | Record<string, *string*[]>                                                                                            | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |
| `result`                                                                                                              | [operations.GetV1ProcurementTendersResponseBody](../../models/operations/get-v1-procurement-tenders-response-body.md) | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |