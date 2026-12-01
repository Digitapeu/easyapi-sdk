# Signals

## Example Usage

```typescript
import { Signals } from "@digitap.eu/easyapi/models/operations";

let value: Signals = {
  hasEformsDocuments: true,
  hasErrata: false,
  hasNoticeChanges: true,
  dfDocumentsPresent: false,
  bundleLinkPresent: true,
  linkedAckIds: [
    44166,
    269801,
    327457,
  ],
};
```

## Fields

| Field                | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `hasEformsDocuments` | *boolean*            | :heavy_check_mark:   | N/A                  |
| `hasErrata`          | *boolean*            | :heavy_check_mark:   | N/A                  |
| `hasNoticeChanges`   | *boolean*            | :heavy_check_mark:   | N/A                  |
| `dfDocumentsPresent` | *boolean*            | :heavy_check_mark:   | N/A                  |
| `bundleLinkPresent`  | *boolean*            | :heavy_check_mark:   | N/A                  |
| `linkedAckIds`       | *number*[]           | :heavy_check_mark:   | N/A                  |