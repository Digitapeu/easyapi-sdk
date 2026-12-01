# GetV1ProcurementTendersNoticeResponse

## Example Usage

```typescript
import { GetV1ProcurementTendersNoticeResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersNoticeResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    data: {
      notice: "<value>",
      noticeNo: "<value>",
      sourceProcedureId: 295141,
      title: "<value>",
      authorityId: 554569,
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
      estimatedValue: 5763.81,
      maxEstimatedValue: 5272.71,
      currency: "Jamaican Dollar",
      publishedAt: new Date("2026-03-15T17:31:15.254Z"),
      deadlineAt: new Date("2026-05-02T10:00:52.009Z"),
      rejectedAt: new Date("2025-03-05T13:21:58.580Z"),
      noticeVersion: 156009,
      currentVersionId: "c9f36c6e-0de9-46ac-87bf-429a4021d5ae",
      versionCreatedAt: new Date("2024-02-24T13:17:00.186Z"),
      fetchedAt: new Date("2024-03-15T11:46:33.865Z"),
      isPublished: false,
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
    },
  },
};
```

## Fields

| Field                                                                                                                              | Type                                                                                                                               | Required                                                                                                                           | Description                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                          | Record<string, *string*[]>                                                                                                         | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `result`                                                                                                                           | [operations.GetV1ProcurementTendersNoticeResponseBody](../../models/operations/get-v1-procurement-tenders-notice-response-body.md) | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |