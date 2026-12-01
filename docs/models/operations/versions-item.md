# VersionsItem

## Example Usage

```typescript
import { VersionsItem } from "@digitap.eu/easyapi/models/operations";

let value: VersionsItem = {
  versionId: "9ce5d174-d4d3-47db-932c-8e747d484f12",
  isCurrent: false,
  createdAt: new Date("2025-06-19T02:35:10.500Z"),
  fetchedAt: new Date("2026-09-24T02:47:44.355Z"),
  sourcePublishedAt: new Date("2026-03-18T22:43:01.316Z"),
  noticeVersion: 49274,
  metadataHash: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `versionId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `isCurrent`                                                                                   | *boolean*                                                                                     | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `fetchedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `sourcePublishedAt`                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `noticeVersion`                                                                               | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `metadataHash`                                                                                | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |