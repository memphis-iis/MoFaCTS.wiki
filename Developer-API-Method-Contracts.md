# Developer API Method Contracts

**Last Updated:** 2026-03-04 | **For:** Developers and integrators

This page defines the minimum contract format required for Meteor methods.

## Scope

- Covers Meteor method calls exposed by `svelte-app/mofacts/server/methods.ts`.
- Focuses on integration-critical behavior: auth, payload shape, side effects, and failures.

## Contract Format (Required)

Each method entry must include:

1. **Method name**
2. **Signature** (argument object/positional schema)
3. **Auth/Roles required**
4. **Inputs** (types, required/optional fields, constraints)
5. **Outputs** (return type/object shape)
6. **Side effects** (collections changed, files/jobs/notifications triggered)
7. **Errors** (code/message and conditions)
8. **Idempotency/ordering notes** (safe retry behavior)

## Standard Entry Template

```markdown
### `methodName`

- Signature: `Meteor.call("methodName", payload)`
- Auth/Roles: `admin | teacher` (example)
- Inputs:
  - `payload.fieldA` (string, required): description
  - `payload.fieldB` (number, optional): description
- Output:
  - `{ ok: true, ... }` on success
- Side effects:
  - Updates `CollectionX`
  - Emits audit log event
- Errors:
  - `not-authorized`: caller missing required role
  - `validation-error`: payload shape invalid
- Idempotency:
  - Safe to retry: no (creates new record each call)
```

## Maintenance Rule

- Method contract docs must be updated in the same PR when method signatures, role checks, or side effects change.
- If contract drift is detected, treat it as a release blocker for integrator-facing changes.

## Suggested Authoring Workflow

1. Extract method names from `methods.ts`.
2. Fill the template for each externally used/integrator-relevant method first.
3. Add code references (`methods.ts` line links) for each contract.
4. Review with a second contributor for auth and error accuracy.

## Current Status

- Contract format is now defined.
- Full per-method catalog is in progress and should be expanded incrementally.

## See Also

- [Developer Documentation Map](Developer-Documentation-Map)
- [Developer API Methods and Publications Reference](Developer-API-Methods-and-Publications-Reference)
- [Developer Architecture](Developer-Architecture)
- [Developer Data Model](Developer-Data-Model)
- [Troubleshooting](Troubleshooting)


