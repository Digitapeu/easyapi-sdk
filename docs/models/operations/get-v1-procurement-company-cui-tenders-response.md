# GetV1ProcurementCompanyCuiTendersResponse

## Example Usage

```typescript
import { GetV1ProcurementCompanyCuiTendersResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementCompanyCuiTendersResponse = {
  headers: {
    "key": [],
  },
  result: {
    data: {
      total: 597164,
      summary: {
        contractCount: 818646,
        authority: 976332,
        supplier: 852774,
        totalValue: 8447.68,
      },
      contracts: [
        {
          contractNumber: "<value>",
          date: "2024-11-12",
          authorityCui: 3179.17,
          authorityName: "<value>",
          supplierCui: 6398.01,
          supplierName: "<value>",
          cpvCode: "<value>",
          description:
            "caring mythology prohibition communicate until politely furthermore instead cannon",
          value: 5669.33,
          procedureType: "<value>",
          link: "<value>",
          source: "<value>",
          sourceUrl: "https://sure-footed-minister.org",
          deadlineDate: "<value>",
          procedureState: null,
          sourceLayer: "<value>",
          sourceLabel: "<value>",
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                                                                                       | Type                                                                                                                                        | Required                                                                                                                                    | Description                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                   | Record<string, *string*[]>                                                                                                                  | :heavy_check_mark:                                                                                                                          | N/A                                                                                                                                         |
| `result`                                                                                                                                    | [operations.GetV1ProcurementCompanyCuiTendersResponseBody](../../models/operations/get-v1-procurement-company-cui-tenders-response-body.md) | :heavy_check_mark:                                                                                                                          | N/A                                                                                                                                         |