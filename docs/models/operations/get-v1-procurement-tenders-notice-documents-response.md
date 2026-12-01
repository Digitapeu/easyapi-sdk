# GetV1ProcurementTendersNoticeDocumentsResponse

## Example Usage

```typescript
import { GetV1ProcurementTendersNoticeDocumentsResponse } from "@digitap.eu/easyapi/models/operations";

let value: GetV1ProcurementTendersNoticeDocumentsResponse = {
  headers: {},
  result: {
    data: {
      items: [
        {
          ackDocId: 714599,
          noticeNo: "<value>",
          documentName: "<value>",
          category: "<value>",
          publishedAt: new Date("2024-06-23T09:33:39.072Z"),
          state: {
            id: 667964,
            text: "<value>",
            localeKey: "<value>",
          },
          authorityId: 412504,
          authorityName: "<value>",
          authorityCui: "<value>",
          supplierName: "<value>",
          supplierCui: "<value>",
          previousPublicationNumber: "<value>",
          caNoticePublicationNumber: "<value>",
          lifecycle: "present",
          firstSeenAt: new Date("2024-09-15T03:25:33.211Z"),
          lastSeenAt: new Date("2025-12-31T03:44:41.076Z"),
          acquisition: "blocked",
          acquisitionReason: "not_acquired_rights_unverified",
        },
      ],
      nextCursor: null,
      notice: "<value>",
      versionId: "3dc3015d-46d4-4a59-8a46-0ca3ae3ef377",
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
    },
  },
};
```

## Fields

| Field                                                                                                                                                 | Type                                                                                                                                                  | Required                                                                                                                                              | Description                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                                             | Record<string, *string*[]>                                                                                                                            | :heavy_check_mark:                                                                                                                                    | N/A                                                                                                                                                   |
| `result`                                                                                                                                              | [operations.GetV1ProcurementTendersNoticeDocumentsResponseBody](../../models/operations/get-v1-procurement-tenders-notice-documents-response-body.md) | :heavy_check_mark:                                                                                                                                    | N/A                                                                                                                                                   |