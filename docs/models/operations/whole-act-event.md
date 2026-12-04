# WholeActEvent

## Example Usage

```typescript
import { WholeActEvent } from "@digitap.eu/easyapi/models/operations";

let value: WholeActEvent = {
  section: "<value>",
  label: "<value>",
  class: "unrecognized",
  act: {
    id: "<id>",
    type: "<value>",
    number: "<value>",
    documentDate: "<value>",
  },
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `section`                                                                                         | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `label`                                                                                           | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `class`                                                                                           | [operations.Class](../../models/operations/class.md)                                              | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `act`                                                                                             | [operations.GetV1LegislationActsIdAct](../../models/operations/get-v1-legislation-acts-id-act.md) | :heavy_check_mark:                                                                                | N/A                                                                                               |