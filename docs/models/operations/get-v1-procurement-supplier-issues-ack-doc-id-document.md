# GetV1ProcurementSupplierIssuesAckDocIdDocument

## Example Usage

```typescript
import { GetV1ProcurementSupplierIssuesAckDocIdDocument } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementSupplierIssuesAckDocIdDocument = {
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
  hasDamages: false,
  documentName: "<value>",
  listFetchedAt: "<value>",
};
```

## Fields

| Field                | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `ackDocId`           | *string*             | :heavy_check_mark:   | N/A                  |
| `noticeNo`           | *string*             | :heavy_check_mark:   | N/A                  |
| `publicationDate`    | *string*             | :heavy_check_mark:   | N/A                  |
| `documentDate`       | *any*                | :heavy_minus_sign:   | N/A                  |
| `contractDate`       | *any*                | :heavy_minus_sign:   | N/A                  |
| `creationDate`       | *any*                | :heavy_minus_sign:   | N/A                  |
| `authorityCui`       | *string*             | :heavy_check_mark:   | N/A                  |
| `authorityName`      | *string*             | :heavy_check_mark:   | N/A                  |
| `supplierCui`        | *string*             | :heavy_check_mark:   | N/A                  |
| `supplierName`       | *string*             | :heavy_check_mark:   | N/A                  |
| `contractNo`         | *string*             | :heavy_check_mark:   | N/A                  |
| `contractName`       | *string*             | :heavy_check_mark:   | N/A                  |
| `prevNoticeNo`       | *string*             | :heavy_check_mark:   | N/A                  |
| `caNoticeNo`         | *string*             | :heavy_check_mark:   | N/A                  |
| `directAcqNo`        | *any*                | :heavy_minus_sign:   | N/A                  |
| `directAcqAwardNo`   | *any*                | :heavy_minus_sign:   | N/A                  |
| `procedureType`      | *string*             | :heavy_check_mark:   | N/A                  |
| `ackDocCategory`     | *string*             | :heavy_check_mark:   | N/A                  |
| `ackDocType`         | *any*                | :heavy_minus_sign:   | N/A                  |
| `noticeState`        | *string*             | :heavy_check_mark:   | N/A                  |
| `hasDamages`         | *boolean*            | :heavy_check_mark:   | N/A                  |
| `cancellationReason` | *any*                | :heavy_minus_sign:   | N/A                  |
| `cancellationDate`   | *any*                | :heavy_minus_sign:   | N/A                  |
| `documentId`         | *any*                | :heavy_minus_sign:   | N/A                  |
| `documentName`       | *string*             | :heavy_check_mark:   | N/A                  |
| `detailFetchedAt`    | *any*                | :heavy_minus_sign:   | N/A                  |
| `listFetchedAt`      | *string*             | :heavy_check_mark:   | N/A                  |