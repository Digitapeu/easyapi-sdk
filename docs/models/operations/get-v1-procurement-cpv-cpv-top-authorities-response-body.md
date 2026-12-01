# GetV1ProcurementCpvCpvTopAuthoritiesResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvTopAuthoritiesResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvTopAuthoritiesResponseBody = {
  data: {
    cpv: "<value>",
    valueBasis: "<value>",
    valueCaveat: "<value>",
    rows: [
      {
        authorityCui: "<value>",
        authorityName: "<value>",
        contractCount: 321156,
        totalValueRon: 7314.83,
        latestDate: "<value>",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                            | [operations.GetV1ProcurementCpvCpvTopAuthoritiesData](../../models/operations/get-v1-procurement-cpv-cpv-top-authorities-data.md) | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |