# GetV1ProcurementSupplierIssuesAckDocIdResponseBody

Success

## Example Usage

```typescript
import { GetV1ProcurementSupplierIssuesAckDocIdResponseBody } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementSupplierIssuesAckDocIdResponseBody = {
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
};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                                 | [operations.GetV1ProcurementSupplierIssuesAckDocIdData](../../models/operations/get-v1-procurement-supplier-issues-ack-doc-id-data.md) | :heavy_check_mark:                                                                                                                     | N/A                                                                                                                                    |