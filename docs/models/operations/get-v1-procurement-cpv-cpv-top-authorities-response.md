# GetV1ProcurementCpvCpvTopAuthoritiesResponse

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvTopAuthoritiesResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvTopAuthoritiesResponse = {
  headers: {},
  result: {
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
  },
};
```

## Fields

| Field                                                                                                                                              | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                          | Record<string, *string*[]>                                                                                                                         | :heavy_check_mark:                                                                                                                                 | N/A                                                                                                                                                |
| `result`                                                                                                                                           | [operations.GetV1ProcurementCpvCpvTopAuthoritiesResponseBody](../../models/operations/get-v1-procurement-cpv-cpv-top-authorities-response-body.md) | :heavy_check_mark:                                                                                                                                 | N/A                                                                                                                                                |