# GetV1ProcurementCpvCpvTopSuppliersResponse

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvTopSuppliersResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvTopSuppliersResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    data: {
      cpv: "<value>",
      valueBasis: "<value>",
      valueCaveat: "<value>",
      rows: [
        {
          supplierCui: "<value>",
          supplierName: "<value>",
          contractCount: 751664,
          totalValueRon: 9060.26,
          latestDate: "<value>",
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                                                                                          | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                      | Record<string, *string*[]>                                                                                                                     | :heavy_check_mark:                                                                                                                             | N/A                                                                                                                                            |
| `result`                                                                                                                                       | [operations.GetV1ProcurementCpvCpvTopSuppliersResponseBody](../../models/operations/get-v1-procurement-cpv-cpv-top-suppliers-response-body.md) | :heavy_check_mark:                                                                                                                             | N/A                                                                                                                                            |