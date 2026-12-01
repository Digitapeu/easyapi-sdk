# GetV1ProcurementCoverageResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementCoverageResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCoverageResponseBody = {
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
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `data`                                                                                                 | [operations.GetV1ProcurementCoverageData](../../models/operations/get-v1-procurement-coverage-data.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |