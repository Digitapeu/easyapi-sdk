# GetV1LegislationActsIdResult

What Portal Legislativ's 'Actiuni suferite' list records for the whole act, as of `observed_at`. `document_date` is the acting document's date, not the date the repeal took effect. `no_repeal_recorded` does not prove the act is in force: a repeal with exceptions is recorded per article.

## Example Usage

```typescript
import { GetV1LegislationActsIdResult } from "@digitap.eu/easyapi/models/operations";

let value: GetV1LegislationActsIdResult = "no_repeal_recorded";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"repeal_recorded" | "no_repeal_recorded" | "indeterminate" | "not_observed" | Unrecognized<string>
```