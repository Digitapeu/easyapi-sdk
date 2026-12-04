# GetV1LegislationActsIdAct

## Example Usage

```typescript
import { GetV1LegislationActsIdAct } from "@digitap.eu/easyapi/models/operations";

let value: GetV1LegislationActsIdAct = {
  id: "<id>",
  type: "<value>",
  number: "<value>",
  documentDate: "<value>",
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `id`                                                                                                | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `type`                                                                                              | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `number`                                                                                            | *string*                                                                                            | :heavy_check_mark:                                                                                  | The acting document's number as the portal prints it; null for an act the portal lists without one. |
| `documentDate`                                                                                      | *string*                                                                                            | :heavy_check_mark:                                                                                  | The acting document's own date, not the date the repeal took effect.                                |