# GetV1ProcurementTendersNoticeData

## Example Usage

```typescript
import { GetV1ProcurementTendersNoticeData } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersNoticeData = {
  notice: "<value>",
  noticeNo: "<value>",
  sourceProcedureId: 702508,
  title: "<value>",
  authorityId: 330969,
  authorityName: "<value>",
  authorityCui: "<value>",
  cpvCode: "<value>",
  cpvName: "<value>",
  procedureType: {
    id: 645504,
    text: "<value>",
    localeKey: "<value>",
  },
  status: {
    id: 875011,
    text: "<value>",
    localeKey: "<value>",
  },
  contractType: {
    id: 357153,
    text: "<value>",
    localeKey: null,
  },
  estimatedValue: 3570.24,
  maxEstimatedValue: 8336.88,
  currency: "Tugrik",
  publishedAt: new Date("2025-04-28T06:48:36.893Z"),
  deadlineAt: null,
  rejectedAt: new Date("2024-10-12T00:20:07.327Z"),
  noticeVersion: 869036,
  currentVersionId: "76766c48-0829-4c6b-ae86-22faeb0d2862",
  versionCreatedAt: new Date("2025-01-19T17:25:49.531Z"),
  fetchedAt: new Date("2024-02-05T03:29:43.538Z"),
  isPublished: true,
  noticeState: {
    id: 907279,
    text: "<value>",
    localeKey: "<value>",
  },
  sections: {
    versions: {
      items: [
        {
          versionId: "b0fae969-aa28-494f-be80-d596046c59ae",
          isCurrent: false,
          createdAt: new Date("2026-11-11T11:35:11.246Z"),
          fetchedAt: new Date("2024-02-11T21:24:55.535Z"),
          sourcePublishedAt: new Date("2026-10-14T14:43:24.111Z"),
          noticeVersion: 796950,
          metadataHash: "<value>",
        },
      ],
      nextCursor: "<value>",
    },
    deadlines: {
      items: [],
      nextCursor: "<value>",
    },
  },
  readContext: {
    asOf: new Date("2025-07-09T18:28:05.705Z"),
    coverage: "unsupported",
  },
};
```

## Fields

| Field                                                                                                                                | Type                                                                                                                                 | Required                                                                                                                             | Description                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `notice`                                                                                                                             | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `noticeNo`                                                                                                                           | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `sourceProcedureId`                                                                                                                  | *number*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `title`                                                                                                                              | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `authorityId`                                                                                                                        | *number*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `authorityName`                                                                                                                      | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `authorityCui`                                                                                                                       | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `cpvCode`                                                                                                                            | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `cpvName`                                                                                                                            | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `procedureType`                                                                                                                      | [operations.GetV1ProcurementTendersNoticeProcedureType](../../models/operations/get-v1-procurement-tenders-notice-procedure-type.md) | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `status`                                                                                                                             | [operations.GetV1ProcurementTendersNoticeStatus](../../models/operations/get-v1-procurement-tenders-notice-status.md)                | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `contractType`                                                                                                                       | [operations.GetV1ProcurementTendersNoticeContractType](../../models/operations/get-v1-procurement-tenders-notice-contract-type.md)   | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `estimatedValue`                                                                                                                     | *number*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `maxEstimatedValue`                                                                                                                  | *number*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `currency`                                                                                                                           | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `publishedAt`                                                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                        | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `deadlineAt`                                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                        | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `rejectedAt`                                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                        | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `noticeVersion`                                                                                                                      | *number*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `currentVersionId`                                                                                                                   | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `versionCreatedAt`                                                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                        | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `fetchedAt`                                                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                        | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `isPublished`                                                                                                                        | *boolean*                                                                                                                            | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `noticeState`                                                                                                                        | [operations.NoticeState](../../models/operations/notice-state.md)                                                                    | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `sections`                                                                                                                           | [operations.Sections](../../models/operations/sections.md)                                                                           | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `readContext`                                                                                                                        | [operations.GetV1ProcurementTendersNoticeReadContext](../../models/operations/get-v1-procurement-tenders-notice-read-context.md)     | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |