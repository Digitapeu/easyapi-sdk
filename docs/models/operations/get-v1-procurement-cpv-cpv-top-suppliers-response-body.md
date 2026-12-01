# GetV1ProcurementCpvCpvTopSuppliersResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementCpvCpvTopSuppliersResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCpvCpvTopSuppliersResponseBody = {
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
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                        | [operations.GetV1ProcurementCpvCpvTopSuppliersData](../../models/operations/get-v1-procurement-cpv-cpv-top-suppliers-data.md) | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |