# GetV1ProcurementCoverageData

## Example Usage

```typescript
import { GetV1ProcurementCoverageData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCoverageData = {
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
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `families`                                                                                                            | [operations.Family](../../models/operations/family.md)[]                                                              | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |
| `readContext`                                                                                                         | [operations.GetV1ProcurementCoverageReadContext](../../models/operations/get-v1-procurement-coverage-read-context.md) | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |