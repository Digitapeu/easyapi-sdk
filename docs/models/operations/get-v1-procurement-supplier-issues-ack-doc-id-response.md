# GetV1ProcurementSupplierIssuesAckDocIdResponse

## Example Usage

```typescript
import { GetV1ProcurementSupplierIssuesAckDocIdResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementSupplierIssuesAckDocIdResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [],
  },
  result: {
    data: {
      document: {
        ackDocId: "<id>",
        noticeNo: "<value>",
        publicationDate: "<value>",
        authorityCui: "<value>",
        authorityName: "<value>",
        supplierCui: "<value>",
        supplierName: "<value>",
        contractNo: "<value>",
        contractName: "<value>",
        prevNoticeNo: "<value>",
        caNoticeNo: "<value>",
        procedureType: "<value>",
        ackDocCategory: "<value>",
        noticeState: "<value>",
        hasDamages: true,
        documentName: "<value>",
        listFetchedAt: "<value>",
      },
    },
  },
};
```

## Fields

| Field                                                                                                                                                   | Type                                                                                                                                                    | Required                                                                                                                                                | Description                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                               | Record<string, *string*[]>                                                                                                                              | :heavy_check_mark:                                                                                                                                      | N/A                                                                                                                                                     |
| `result`                                                                                                                                                | [operations.GetV1ProcurementSupplierIssuesAckDocIdResponseBody](../../models/operations/get-v1-procurement-supplier-issues-ack-doc-id-response-body.md) | :heavy_check_mark:                                                                                                                                      | N/A                                                                                                                                                     |