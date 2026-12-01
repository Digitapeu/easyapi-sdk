# GetV1ProcurementTendersNoticeDocumentsData

## Example Usage

```typescript
import { GetV1ProcurementTendersNoticeDocumentsData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersNoticeDocumentsData = {
  items: [],
  nextCursor: "<value>",
  notice: "<value>",
  versionId: "798fe953-9cb9-48bf-813d-1d0b549bf55a",
  signals: {
    hasEformsDocuments: true,
    hasErrata: true,
    hasNoticeChanges: false,
    dfDocumentsPresent: true,
    bundleLinkPresent: false,
    linkedAckIds: [
      765008,
      927513,
    ],
  },
  readContext: {
    asOf: new Date("2026-02-01T19:40:06.182Z"),
    coverage: "unsupported",
  },
};
```

## Fields

| Field                                                                                                                                               | Type                                                                                                                                                | Required                                                                                                                                            | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `items`                                                                                                                                             | [operations.GetV1ProcurementTendersNoticeDocumentsItem](../../models/operations/get-v1-procurement-tenders-notice-documents-item.md)[]              | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `nextCursor`                                                                                                                                        | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `notice`                                                                                                                                            | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `versionId`                                                                                                                                         | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `signals`                                                                                                                                           | [operations.Signals](../../models/operations/signals.md)                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `readContext`                                                                                                                                       | [operations.GetV1ProcurementTendersNoticeDocumentsReadContext](../../models/operations/get-v1-procurement-tenders-notice-documents-read-context.md) | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |