# DeadlinesItem

## Example Usage

```typescript
import { DeadlinesItem } from "@digitap.eu/easyapi/models/operations";

let value: DeadlinesItem = {
  kind: "tender_receipt",
  at: new Date("2025-07-27T09:10:39.839Z"),
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `kind`                                                                                                            | [operations.GetV1ProcurementTendersNoticeKind](../../models/operations/get-v1-procurement-tenders-notice-kind.md) | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `at`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                     | :heavy_check_mark:                                                                                                | N/A                                                                                                               |