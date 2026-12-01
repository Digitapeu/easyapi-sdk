# Family

## Example Usage

```typescript
import { Family } from "@digitap.eu/easyapi/models/operations";

let value: Family = {
  family: "<value>",
  ingestion: "disabled",
  coverage: "unknown",
  window: {
    from: "<value>",
    to: "<value>",
  },
  lastSuccessAt: new Date("2024-04-15T23:38:05.896Z"),
  lagSeconds: 222069,
  gaps: [],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `family`                                                                                      | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `ingestion`                                                                                   | [operations.Ingestion](../../models/operations/ingestion.md)                                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `coverage`                                                                                    | [operations.FamilyCoverage](../../models/operations/family-coverage.md)                       | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `window`                                                                                      | [operations.Window](../../models/operations/window.md)                                        | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lastSuccessAt`                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lagSeconds`                                                                                  | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `gaps`                                                                                        | [operations.Gap](../../models/operations/gap.md)[]                                            | :heavy_check_mark:                                                                            | N/A                                                                                           |