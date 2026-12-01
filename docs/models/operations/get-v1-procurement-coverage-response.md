# GetV1ProcurementCoverageResponse

## Example Usage

```typescript
import { GetV1ProcurementCoverageResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCoverageResponse = {
  headers: {
    "key": [],
  },
  result: {
    data: {
      families: [
        {
          family: "<value>",
          ingestion: "degraded",
          coverage: "partial",
          window: {
            from: "<value>",
            to: "<value>",
          },
          lastSuccessAt: new Date("2024-07-24T09:39:50.681Z"),
          lagSeconds: 191013,
          gaps: [],
        },
      ],
      readContext: {
        asOf: new Date("2025-07-26T01:47:28.176Z"),
        coverage: "unsupported",
      },
    },
  },
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                               | Record<string, *string*[]>                                                                                              | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `result`                                                                                                                | [operations.GetV1ProcurementCoverageResponseBody](../../models/operations/get-v1-procurement-coverage-response-body.md) | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |