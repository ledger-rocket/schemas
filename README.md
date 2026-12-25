# LedgerRocket JSON Schemas

Hosted JSON Schemas describing LedgerRocket financial events, ledger templates, and supporting types. All schemas live at **https://ledger-rocket.github.io/schemas/** and are designed for direct consumption by editors, CI pipelines, and validation libraries.

## Latest Schemas

| Path | Description | URL |
| --- | --- | --- |
| `domain/event.schema.json` | Financial event requests submitted to the Event Service | https://ledger-rocket.github.io/schemas/domain/event.schema.json |
| `domain/template.schema.json` | Ledger templates that transform events into transfers | https://ledger-rocket.github.io/schemas/domain/template.schema.json |
| `domain/workflow.schema.json` | Workflow definitions that chain template executions | https://ledger-rocket.github.io/schemas/domain/workflow.schema.json |
| `domain/expected-transfer.schema.json` | Expected transfer output for template validation/testing | https://ledger-rocket.github.io/schemas/domain/expected-transfer.schema.json |
| `domain/access-grant-log-row.schema.json` | One ledger-service access-grant log row as the exporter writes it to the write-once audit store | https://ledger-rocket.github.io/schemas/domain/access-grant-log-row.schema.json |
| `domain/access-grant-alert.schema.json` | One ledger-service access-grant alert on the alerts topic | https://ledger-rocket.github.io/schemas/domain/access-grant-alert.schema.json |
| `common/defs.schema.json` | Shared `$defs` referenced by the domain schemas | https://ledger-rocket.github.io/schemas/common/defs.schema.json |

Recent template change: `domain/template.schema.json` adds two optional top-level fields, and the published version stays at **v1.0.0**. `execution_class` names the template's execution class. `execution_approval` carries `mode` (`never`, `always` or `conditional`), a `description` that every mode except `never` requires, a `condition` that names a boolean variable of the template and that only `conditional` takes, and an optional `proposal_ttl` of at most 168 hours, such as `72h` or `7d`. A template without `execution_approval` posts without approval, as `never`. Under `conditional`, each example states `expected_approval`. No third party reads the template schema yet, so the fields change the current schema in place, with no version bump and no frozen copy; `domain/v1.0.0/template.schema.json` is unchanged. Each consumer takes the fields in its own ticket. accounting-rule-engine pins `domain/v1.0.0/template.schema.json` by path and moves to `domain/template.schema.json` in its own ticket. event-service2 bakes the latest `domain/template.schema.json` into its image at build time, and template-agent fetches the latest file at runtime, so each accepts the fields from its next build or fetch. An event-service2 image built before this change drops a template that carries either field, so accounting-rule-engine must not serve such a template in an environment until that environment's writer is rebuilt.

New schemas: `domain/access-grant-log-row.schema.json` and `domain/access-grant-alert.schema.json`, each with its frozen `domain/v1.0.0/` copy. ledger-service writes one row object per access-grant log row to a write-once (S3 Object Lock) audit store, and publishes an alert for a row that carries one, or for the clear of an export stop. Each object and each alert carries a `$schema` property that must be the frozen v1.0.0 URL (a `const`, not the URL enum of the event schemas), because a stored object must keep naming the version it was written under. For the same reason each frozen copy has its own `$id` (the v1.0.0 URL), different from its latest file's, so a verifier can load v1.0.0 and a later version side by side, as the v2.0.0 files do; the v1.0.0 copies of the other schemas share one `$id` with their latest file. Row objects are the RFC 8785 bytes of a canonical form that refuses JSON numbers, so every integer in a row object is a decimal string; alerts are plain JSON with integers as numbers. Field names and values follow the fleet API conventions: `create_time`, `stop_time` and `clear_time` are RFC 3339 UTC instants with exactly 3 fraction digits (the form of `common/v2.0.0` `$defs/timestamp`), the row object adds `create_submillisecond_micros`, the microseconds within that millisecond that the row hash covers, and the alert `kind` values are `GRANT_LOG_ROW` and `EXPORT_STOP_CLEARED`. The instant pattern also bounds each field and refuses a leap second, and `check_instances.py` asserts `format: date-time` for these suites (through `rfc3339-validator`, which the CI job installs), so an impossible date such as `2026-02-30` fails CI. Stored objects cite these files for their whole retention (at least 400 days), so a change to a frozen copy ships as a new version, not an edit. Fixtures built by ledger-service's document functions from test rows (the version 1 row hashes are placeholders, because ledger-service computes that hash in SQL), with one invalid case per rule, live under `tests/access-grant-log-row/` and `tests/access-grant-alert/`, and `.github/scripts/check_instances.py` runs them against the latest and the frozen copies.

Recent event change: each `accounts` entry now carries `account_id` XOR `external_account_id` (exactly one; `purpose` stays required). `external_account_id` is the customer-supplied external account id, resolved to a Ledger Service account for the site. This matches the contract both Event Service engines already enforce (supplying both or neither is a 422) and relaxes the schema, so existing instances stay valid and the published version stays at **v1.0.0**.

Recent event change: `$schema` is now an enum of the two published event schema URLs, `https://ledger-rocket.github.io/schemas/domain/event.schema.json` and `https://ledger-rocket.github.io/schemas/domain/v1.0.0/event.schema.json`, in place of the pattern `^https://ledger-rocket\.github\.io/schemas/.*$`. The pattern admitted any URL under the site, so `https://ledger-rocket.github.io/schemas/event/1.0.0`, which returns 404, passed validation. Event Service validates an event against this schema on `POST /api/v1/events:validate` and `POST /api/v1/events:validate:explain` only; the commit path `POST /api/v1/events` does not validate against it. accounting-rule-engine validates each template example's `event_request` against it through the template schema when a template is saved or validated. A value that these paths validate now names a schema that exists. This tightens validation only for `$schema` values outside the two published URLs, and the dashboard stops writing the dead value before this change merges, so the published version stays at **v1.0.0** and the frozen `domain/v1.0.0/` copy carries the same change.

Recent audit-slug change: `revision` now means the revision the record claims, not a count of approval attempts. Since v5.0.0, accounting-rule-engine stores each new audit record once per `site_id`, `model_name`, `model_id` and revision, and refuses a second writer at a taken revision. Within one `site_id`, `model_name` and `model_id`, no two records claim the same revision, and the claimed revisions order the history. Records written before revisions were claimed may repeat a revision; they are ordered by `transition_date` and come before every claimed record. Only the description changes; the type and the bounds stay, so every existing instance stays valid.

Recent audit-slug change: `description` now carries `pattern: \S`, so a value made only of whitespace is refused. It satisfied `minLength: 1` while recording no reason for the change, and accounting-rule-engine has refused it where the slug is written since v1.41.15 and publishes the same pattern on `AuditSlug.description`. This tightens validation only for whitespace-only descriptions, and none is stored: of 14,260 audit slugs across every dev site, none has a whitespace-only description. The 1,109 blank ones are empty strings, which `minLength: 1` already refused. As the note below says, this schema carries no `version` field to bump.

Recent audit-slug change: `description` now carries `maxLength: 1000` in place of `maxLength: 500`. accounting-rule-engine enforces `1..1000` where the slug is written and publishes the same bound on `AuditSlug.description`, and the reject path copies a `rejection_reason` this schema already bounds at 1000 characters into that field, so 500 refused records the service accepts. This relaxes validation, so every existing instance stays valid. This schema carries no `version` field and no frozen copy under `domain/v1.0.0/`, unlike the schemas in the table above, so there is no version line to hold or to bump; PRO-6563 decides whether it joins that set.
Recent audit-slug change: `common/defs.schema.json#/$defs/modelName`, which only `domain/audit-slug.schema.json` references, now enumerates `workflow` alongside `template` and `rule`. accounting-rule-engine stores workflow audit slugs with `model_name: workflow` and publishes all three values on `ModelName`, so the two-value enum refused every workflow audit record the service writes. This relaxes validation, so every existing instance stays valid, and the frozen `common/v1.0.0/` copy carries the same change so a pinned consumer is not left refusing them.

Recent audit-slug change: `description` now carries `maxLength: 1000` in place of `maxLength: 500`. accounting-rule-engine enforces `1..1000` where the slug is written and publishes the same bound on `AuditSlug.description`, and the reject path copies a `rejection_reason` this schema already bounds at 1000 characters into that field, so 500 refused records the service accepts. This relaxes validation, so every existing instance stays valid. This schema carries no `version` field and no frozen copy under `domain/v1.0.0/`, unlike the schemas in the table above, so there is no version line to hold or to bump; PRO-6563 decides whether it joins that set. A whitespace-only description stays admitted here and refused by the service, which publishes `pattern: \S` on the same field; that tightening is tracked separately as PRO-6562.

Recent template change: `accounting_treatments[].policy_refs[].version` now carries `maximum: 9999` alongside its existing `minimum: 1`. Policy versions are edition years (IAS 1 2023, CONCEPTUAL_FRAMEWORK 2018) or small revision numbers, so four digits admit every real version, and accounting-rule-engine already enforces the same `1..9999` bound in code and in its OpenAPI document. This tightens validation only for versions of five or more digits, which no real policy carries, so the published version stays at **v1.0.0**.

Recent template change: `common/defs.schema.json#/$defs/policyId`, which `accounting_treatments[].policy_refs[].id` references, now carries `pattern: ^[A-Z0-9][A-Z0-9./_-]*[A-Z0-9]$` in place of the mixed-case `^[A-Za-z0-9][A-Za-z0-9./_-]*[A-Za-z0-9]$`; `minLength: 1` and `maxLength: 100` are unchanged. accounting-rule-engine enforces exactly this pattern and this length on every template it accepts and every template it serves, and publishes both on `PolicyRef.id`, so the schema and the service now state one shape instead of two. This refuses a lowercase letter, which two dev templates carried (`IFRS15.Revenue`) before they were repaired to the spelling four other templates already used; every remaining policy id on dev and every example in this repo is uppercase, so the published version stays at **v1.0.0**.

Recent workflow change: workflow schema **v1.0.0** requires top-level `accounting_treatment` and `category` fields. `accounting_treatment` is workflow-level prose; detailed accounting policies remain on referenced templates. `category` is an open-vocabulary `UPPER_SNAKE_CASE` business category.

Recent change: template scopes now accept any lower snake case identifier defined by the template (beyond the legacy `primary` / `secondary` values), and the shared treatment-type enum documents the full adapter-supported set. These tighten validation but remain compatible with existing schema consumers, so the published version stays at **v1.0.0**.

Each schema exposes a top-level `"version"` field. When a breaking change is released, the major version increments and a frozen copy is published under `vX.Y.Z/`. The current published version is **v1.0.0**:

```
common/v1.0.0/defs.schema.json
domain/v1.0.0/event.schema.json
domain/v1.0.0/template.schema.json
domain/v1.0.0/workflow.schema.json
domain/v1.0.0/expected-transfer.schema.json
domain/v1.0.0/access-grant-log-row.schema.json
domain/v1.0.0/access-grant-alert.schema.json
```

## v2.0.0

v2.0.0 is the AEP naming of the same contracts (PRO-3419). It is published only under `common/v2.0.0/` and `domain/v2.0.0/`:

```
common/v2.0.0/defs.schema.json
domain/v2.0.0/event.schema.json
domain/v2.0.0/template.schema.json
domain/v2.0.0/workflow.schema.json
domain/v2.0.0/expected-transfer.schema.json
```

Each v2.0.0 file has its own `$id` under `v2.0.0/`, and every `$ref` in it names a v2.0.0 URL.
The unversioned files and the v1.0.0 copies stay on v1, so v1 readers do not change.
The v1.0.0 copies `$ref` the unversioned files, so the unversioned files move to v2 only after the last v1 reader moves.
The v2.0.0 event schema accepts the three published event URLs in `$schema` (unversioned, v1.0.0, v2.0.0): the Event Service accepts each of them as a label and holds the body to the v2.0.0 shape. New writers name `domain/v2.0.0/event.schema.json`.

| v1 field | v2.0.0 field | v2.0.0 value |
| --- | --- | --- |
| event `amount`, expected transfer `amount` | `amount_minor` | integer string in minor units: digits only, no sign, no leading zero, at most 9223372036854775807 |
| template `legs[].amount` | `legs[].amount_minor` | a reference, or a literal integer string as above |
| event `occurred_at` | `occur_time` | RFC 3339 UTC with `Z` and exactly 3 fraction digits, such as `2023-11-23T13:30:00.000Z` |
| event `ledger_timestamp` | `post_time` | as `occur_time`, not before `1970-01-01T00:00:00.000Z` |
| event `is_reversal` | `reversal` | boolean, unchanged |
| template `name`, template `examples[].name`, workflow `name` | `display_name` | 1 to 255 characters |
| expected transfer `debit_account_name`, `credit_account_name` | `debit_account_display_name`, `credit_account_display_name` | at most 255 characters |
| template `variables[].name`, `validations[].name` | `key` | unchanged pattern |
| template `execution_approval.proposal_ttl` (`"72h"`, `"7d"`) | `execution_approval.proposal_ttl_millis` | integer milliseconds, a whole number of hours from 3600000 to 604800000 |
| values of event `directives`, template `capabilities` and `execution_approval.mode`, `$defs/treatmentType`, `$defs/financialImpact` and `$defs/modelName` (`seed_mode`, `never`, `cash_movement`) | unchanged field names | UPPER_SNAKE values (`SEED_MODE`, `NEVER`, `CASH_MOVEMENT`) |
| template 7010 example metadata `quote_expires_at` | `quote_expire_time` | unchanged: integer Unix milliseconds |

Inside template CEL, `amount_minor` and every instant, such as `event.occur_time`, are integers (minor units, Unix milliseconds), as in v1: only the names change.
The engine parses the wire string once at the boundary, `extra_metadata` instants stay integer milliseconds, and CEL has no timestamp type or `timestamp(...)` call here (owner decision, Eralp, 2026-11-16).

`$defs/unixTimestamp` is `$defs/timestamp` in v2.0.0, `$defs/positiveAmount` and `$defs/nonNegativeAmount` are integer strings, and `$defs/displayName` is new.
The fixtures under `tests/v2.0.0/` and the root `examples` of the v2.0.0 schemas are checked in CI by `.github/scripts/check_instances.py`.

## v3.0.0

v3.0.0 changes the money values of the template contract from JSON numbers to decimal text (PRO-9017). It keeps the v1 field names, so it does not include the v2.0.0 renames. It holds three files:

```
common/v3.0.0/defs.schema.json
domain/v3.0.0/template.schema.json
domain/v3.0.0/expected-transfer.schema.json
```

| Field | v1 | v3.0.0 |
| --- | --- | --- |
| template `examples[].event_request.amount` | JSON integer, 0 to 9223372036854775807 | decimal text, `"0"` to `"9223372036854775807"`, no sign, no leading zero |
| `examples[].expected_transfers[].amount`, and `amount` of the expected transfer | JSON integer, 1 or more | decimal text, `"1"` to `"9223372036854775807"` |
| template `variables[].type` | `string`, `integer`, `boolean` | also `money`: the exported value is decimal text, `^-?(?:0\|[1-9][0-9]{0,32})$`; `integer` stays a JSON number, for counts |

A JSON number in one of the two amount fields is refused. All other fields and rules are those of `domain/template.schema.json`; a literal `legs[].amount` stays a JSON integer.
The event of a template example is `$defs/exampleEvent` in the template schema. Its `$schema` still names a v1 event URL, as a label.
Each v3.0.0 file has its own `$id`, and every `$ref` in it stays inside v3.0.0. The unversioned, v1.0.0 and v2.0.0 files do not change, so a service reads text amounts only after it moves to the v3.0.0 URLs. accounting-rule-engine and event-service2 move together.
The fixtures under `tests/v3.0.0/` are checked in CI by `.github/scripts/check_instances.py`.

### Why v3.0.0 has the v1 names

A version number gives the order of publication. It does not name a set of field names. For templates and expected transfers, v3.0.0 follows v1, not v2.0.0. A reader of a v2.0.0 file does not move to v3.0.0.

- accounting-rule-engine and event-service2 use the v1 names for templates today, and event-service2 refuses a v2.0.0 key in the event of a template example. No service loads the v2.0.0 template or expected-transfer file.
- v3.0.0 has no event schema and no workflow schema, because neither contract changes. The newest event schema stays v2.0.0. Do not publish an event schema under v3.0.0.
- The next major version of any schema takes the next free number, v4.0.0, and uses the v2.0.0 names. Two changes are planned for it: the event with `workflow_id` and `step_code` required (PRO-16061), and the template with the v2.0.0 names, text amounts and `money` (PRO-19354).

## Editor Integration

Add a `$schema` declaration that points at the hosted URL—relative paths are intentionally unsupported:

```json
{
  "$schema": "https://ledger-rocket.github.io/schemas/domain/v1.0.0/template.schema.json",
  "template_id": 125,
  "site_id": 1,
  "name": "Universal Peer-to-Peer Transfer with Fee"
  /* … */
}
```

## Programmatic Validation Examples

These examples demonstrate JSON Schema structure checking only. The Python candidate deliberately has an empty `examples` array, and the Node.js snippet reuses that structure. Neither is an ARE-ready authored template. Schema validation does not execute expressions, resolve accounts, or compare generated transfers with expected transfers.

For template authoring, follow the [executable-example requirements](https://github.com/ledger-rocket/claude-plugins/blob/main/ledgerrocket-workflows/skills/template-update/SKILL.md#never-delete-examples) and the [authoring validation procedure](https://github.com/ledger-rocket/claude-plugins/blob/main/ledgerrocket-workflows/skills/template-update/SKILL.md#step-5-validate-changes). Supply at least one executable example and validate every example before submitting the template to ARE. Fix failing logic or examples rather than deleting examples to obtain a pass.

### Python (`jsonschema` ≥ 4.18)

```python
import json
from urllib.request import urlopen
from jsonschema import Draft202012Validator, RefResolver

BASE = "https://ledger-rocket.github.io/schemas/domain/"
SCHEMAS = {
    "template": json.load(urlopen(f"{BASE}v1.0.0/template.schema.json")),
    "event": json.load(urlopen(f"{BASE}v1.0.0/event.schema.json")),
    "expected": json.load(urlopen(f"{BASE}v1.0.0/expected-transfer.schema.json")),
}
refs = {SCHEMAS[name]["$id"]: doc for name, doc in SCHEMAS.items()}
refs["https://ledger-rocket.github.io/schemas/common/defs.schema.json"] = json.load(
    urlopen("https://ledger-rocket.github.io/schemas/common/v1.0.0/defs.schema.json")
)
resolver = RefResolver.from_schema(SCHEMAS["template"], store=refs)

candidate = {
    "template_id": 125,
    "site_id": 1,
    "name": "Demo Template",
    "description": "Example template",
    "trigger": "demo_event",
    "accounting_treatments": [
        {
            "type": "cash_movement",
            "policy_refs": [{"id": "IFRS9.CASH"}],
            "description": "Cash movement"
        }
    ],
    "account_code_validations": [
        {"purpose": "from", "mask": "21010", "description": "Customer account"},
        {"purpose": "to", "mask": "21010", "description": "Counterparty account"}
    ],
    "product": "PAYMENTS",
    "event_type": "TRANSFER",
    "category": "TRANSFER",
    "variables": [
        {"name": "from_account", "description": "Debit account", "value": "accounts.from.account_id"},
        {"name": "to_account", "description": "Credit account", "value": "accounts.to.account_id"},
        {"name": "transfer_amount", "description": "Amount", "value": "event.amount"}
    ],
    "validations": [
        {"name": "amount_positive", "expression": "event.amount > 0", "description": "Amount must be positive"}
    ],
    "legs": [
        {
            "leg_number": 1,
            "debit_account": "from_account",
            "debit_account_type": "LIABILITY",
            "credit_account": "to_account",
            "credit_account_type": "LIABILITY",
            "amount": "transfer_amount",
            "description": "Move funds",
            "ledger_scope": "primary",
            "treatment_type": "cash_movement"
        }
    ],
    "metadata_schema": {
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "type": "object",
        "properties": {
            "reference": {"type": "string"}
        },
        "additionalProperties": False
    },
    "examples": []
}

Draft202012Validator(SCHEMAS["template"], resolver=resolver).validate(candidate)
print("template structure passes JSON Schema validation; ARE execution is not validated")
```

### Node.js (`ajv` ≥ 8)

```bash
npm install ajv@^8 ajv-formats node-fetch
```

```javascript
import fetch from "node-fetch"; // Node 18+ can use global fetch
import Ajv2020 from "ajv/dist/2020.js";
import addFormats from "ajv-formats";

const BASE = "https://ledger-rocket.github.io/schemas/";
const [defs, eventSchema, expectedSchema, templateSchema] = await Promise.all([
  fetch(`${BASE}common/v1.0.0/defs.schema.json`).then((res) => res.json()),
  fetch(`${BASE}domain/v1.0.0/event.schema.json`).then((res) => res.json()),
  fetch(`${BASE}domain/v1.0.0/expected-transfer.schema.json`).then((res) => res.json()),
  fetch(`${BASE}domain/v1.0.0/template.schema.json`).then((res) => res.json()),
]);

const ajv = new Ajv2020({ strict: false });
addFormats(ajv);
ajv.addSchema(defs);
ajv.addSchema(eventSchema);
ajv.addSchema(expectedSchema);
const validate = ajv.compile(templateSchema);

const candidate = { /* same structure as the Python example */ };

if (!validate(candidate)) {
  console.error(validate.errors);
  process.exit(1);
}

console.log("template structure passes JSON Schema validation; ARE execution is not validated");
```

## Contributing

1. Create a working branch from the latest `main`.
2. Update the relevant schema under `common/` or `domain/` on that branch.
3. Bump the `"version"` field when the contract changes. Increment the major version for a breaking change.
4. Include the frozen schema copy under `vX.Y.Z/` in the release PR when preparing a release tag.
5. Commit and push the working branch, then open a PR. Obtain the required review approval and passing checks.
6. Merge the reviewed PR into `main` only with explicit merge authorization. Never push directly to `main`.
7. GitHub Pages publication follows the merge to `main`. Verify publication before using the updated hosted schemas.
