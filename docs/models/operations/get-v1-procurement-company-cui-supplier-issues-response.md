# GetV1ProcurementCompanyCuiSupplierIssuesResponse

## Example Usage

```typescript
import { GetV1ProcurementCompanyCuiSupplierIssuesResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCompanyCuiSupplierIssuesResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [],
    "key2": [],
  },
  result: {
    data: {
      rows: [],
      pagination: {
        limit: 16097,
        offset: 463705,
        returned: 174904,
      },
    },
  },
};
```

## Fields

| Field                                                                                                                                                      | Type                                                                                                                                                       | Required                                                                                                                                                   | Description                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                                  | Record<string, *string*[]>                                                                                                                                 | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |
| `result`                                                                                                                                                   | [operations.GetV1ProcurementCompanyCuiSupplierIssuesResponseBody](../../models/operations/get-v1-procurement-company-cui-supplier-issues-response-body.md) | :heavy_check_mark:                                                                                                                                         | N/A                                                                                                                                                        |