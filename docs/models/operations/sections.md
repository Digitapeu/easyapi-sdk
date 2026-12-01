# Sections

## Example Usage

```typescript
import { Sections } from "@digitap.eu/easyapi/models/operations";

let value: Sections = {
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
};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `versions`                                                   | [operations.Versions](../../models/operations/versions.md)   | :heavy_check_mark:                                           | N/A                                                          |
| `deadlines`                                                  | [operations.Deadlines](../../models/operations/deadlines.md) | :heavy_check_mark:                                           | N/A                                                          |