# GetV1ProcurementCpvCpvTopAuthoritiesData

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvTopAuthoritiesData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvTopAuthoritiesData = {
  cpv: "<value>",
  valueBasis: "<value>",
  valueCaveat: "<value>",
  rows: [],
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `cpv`                                                                                                                             | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `valueBasis`                                                                                                                      | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `valueCaveat`                                                                                                                     | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `source`                                                                                                                          | *string*                                                                                                                          | :heavy_minus_sign:                                                                                                                | N/A                                                                                                                               |
| `sourceUrl`                                                                                                                       | *string*                                                                                                                          | :heavy_minus_sign:                                                                                                                | N/A                                                                                                                               |
| `rows`                                                                                                                            | [operations.GetV1ProcurementCpvCpvTopAuthoritiesRow](../../models/operations/get-v1-procurement-cpv-cpv-top-authorities-row.md)[] | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |