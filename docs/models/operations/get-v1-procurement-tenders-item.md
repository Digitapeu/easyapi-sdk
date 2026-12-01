# GetV1ProcurementTendersItem

## Example Usage

```typescript
import { GetV1ProcurementTendersItem } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersItem = {
  notice: "<value>",
  noticeNo: "<value>",
  sourceProcedureId: 722320,
  title: "<value>",
  authorityId: 626391,
  authorityName: "<value>",
  authorityCui: "<value>",
  cpvCode: "<value>",
  cpvName: "<value>",
  procedureType: {
    id: 511986,
    text: "<value>",
    localeKey: "<value>",
  },
  status: {
    id: 571286,
    text: "<value>",
    localeKey: "<value>",
  },
  contractType: {
    id: 782675,
    text: "<value>",
    localeKey: "<value>",
  },
  estimatedValue: 5413.35,
  maxEstimatedValue: 9535.49,
  currency: "Australian Dollar",
  publishedAt: new Date("2026-04-14T21:50:54.545Z"),
  deadlineAt: new Date("2025-05-27T04:46:08.483Z"),
  rejectedAt: new Date("2026-08-11T15:17:10.353Z"),
  noticeVersion: 718402,
  currentVersionId: "28537284-e434-4659-93ac-cc7a417e5721",
  versionCreatedAt: new Date("2026-02-14T09:46:27.931Z"),
  fetchedAt: new Date("2024-08-17T16:56:09.380Z"),
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `notice`                                                                                                                | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `noticeNo`                                                                                                              | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `sourceProcedureId`                                                                                                     | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `title`                                                                                                                 | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `authorityId`                                                                                                           | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `authorityName`                                                                                                         | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `authorityCui`                                                                                                          | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `cpvCode`                                                                                                               | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `cpvName`                                                                                                               | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `procedureType`                                                                                                         | [operations.GetV1ProcurementTendersProcedureType](../../models/operations/get-v1-procurement-tenders-procedure-type.md) | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `status`                                                                                                                | [operations.GetV1ProcurementTendersStatus](../../models/operations/get-v1-procurement-tenders-status.md)                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `contractType`                                                                                                          | [operations.GetV1ProcurementTendersContractType](../../models/operations/get-v1-procurement-tenders-contract-type.md)   | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `estimatedValue`                                                                                                        | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `maxEstimatedValue`                                                                                                     | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `currency`                                                                                                              | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `publishedAt`                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                           | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `deadlineAt`                                                                                                            | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                           | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `rejectedAt`                                                                                                            | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                           | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `noticeVersion`                                                                                                         | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `currentVersionId`                                                                                                      | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `versionCreatedAt`                                                                                                      | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                           | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |
| `fetchedAt`                                                                                                             | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                           | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |