# GetV1ProcurementCompanyCuiSupplierIssuesData

## Example Usage

```typescript
import { GetV1ProcurementCompanyCuiSupplierIssuesData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCompanyCuiSupplierIssuesData = {
  rows: [],
  pagination: {
    limit: 16097,
    offset: 463705,
    returned: 174904,
  },
};
```

## Fields

| Field                                                                                                                                                 | Type                                                                                                                                                  | Required                                                                                                                                              | Description                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rows`                                                                                                                                                | [operations.GetV1ProcurementCompanyCuiSupplierIssuesRow](../../models/operations/get-v1-procurement-company-cui-supplier-issues-row.md)[]             | :heavy_check_mark:                                                                                                                                    | N/A                                                                                                                                                   |
| `pagination`                                                                                                                                          | [operations.GetV1ProcurementCompanyCuiSupplierIssuesPagination](../../models/operations/get-v1-procurement-company-cui-supplier-issues-pagination.md) | :heavy_check_mark:                                                                                                                                    | N/A                                                                                                                                                   |
| `source`                                                                                                                                              | *string*                                                                                                                                              | :heavy_minus_sign:                                                                                                                                    | N/A                                                                                                                                                   |
| `sourceUrl`                                                                                                                                           | *string*                                                                                                                                              | :heavy_minus_sign:                                                                                                                                    | N/A                                                                                                                                                   |