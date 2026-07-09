# Document Assistant Framework

## What This Is

This project should be built as one reusable framework for structured record creation, not as separate one-off assistants for Prime Contract, Commitment, RFI, and every future document type.

The assistant needs three hard inputs per document type:

1. Source documentation for the target tool or workflow
2. Exact field definitions and validation rules
3. A schema-driven UI contract for generative form rendering

If any of those are missing, the assistant will drift and produce unreliable records.

## Recommended Architecture

### 1. Shared Framework

Build one `document assistant` runtime that handles:

- document type selection
- field state management
- missing-field detection
- validation
- generative form rendering
- preview and confirmation
- optional submission into the target app

This runtime should not know Prime Contract or RFI specifics directly. Those belong in document definitions.

### 2. Document Type Registry

Each document type should be represented by a machine-readable definition object.

Suggested shape:

```ts
type DocumentTypeDefinition = {
  id: string;
  label: string;
  targetSystem: string;
  documentationSources: Array<{
    title: string;
    location: string;
    kind: 'url' | 'file' | 'internal-doc';
  }>;
  fields: Array<{
    id: string;
    label: string;
    type: 'text' | 'textarea' | 'number' | 'currency' | 'date' | 'select' | 'multiselect' | 'boolean';
    required: boolean;
    helpText?: string;
    placeholder?: string;
    options?: Array<{ label: string; value: string }>;
    validation?: {
      min?: number;
      max?: number;
      pattern?: string;
    };
    dependencies?: Array<{
      fieldId: string;
      rule: string;
    }>;
  }>;
  submission: {
    mode: 'draft' | 'submit';
    endpoint: string;
    payloadMapper: string;
  };
};
```

Each record type should live in a dedicated file such as:

- `document-types/prime-contract.ts`
- `document-types/commitment.ts`
- `document-types/rfi.ts`

### 3. Documentation Layer

Each document type needs a deterministic documentation source list.

Preferred order:

1. Machine-readable schema exported from the source system
2. Internal product documentation with exact field semantics
3. UI screenshots or manual notes only as a fallback

Risk:
If the only source is prose or screenshots, the assistant will not be safe enough for production submission.

### 4. Schema-Driven UI

The form UI should be generated from the document definition, not hand-built per record type.

The generative UI should support:

- grouped sections
- required/optional markers
- inline help text
- field-level validation
- conditional visibility
- assistant prompts for missing fields
- preview mode before submission

This creates one durable rendering engine instead of repeated UI work.

### 5. Conversation Contract

The assistant should:

1. ask the user which record type they want to create
2. load the matching document definition
3. prefill any known context
4. render the form
5. ask only for missing or invalid values
6. keep the form and conversation in sync
7. show a final review state
8. draft or submit the payload

The assistant should never ask broad open-ended questions when the schema can drive a precise field request.

### 6. Submission Layer

Submission logic should be isolated from the conversation and UI layers.

Each document type should provide:

- target endpoint or mutation
- payload transformation rules
- draft vs final submission behavior
- error mapping back to user-friendly field errors

This separation keeps the framework reusable across multiple systems or APIs.

## Phase 1 Recommendation

The right first vertical slice is:

- one shared document assistant runtime
- one schema-driven form renderer
- one document definition format
- one fully implemented record type

Best phase-1 candidate:

- `RFI`, if its workflow is simpler and lower-risk

Best validation-heavy candidate:

- `Commitment`, if exact field rules already exist

Avoid starting with:

- `Prime Contract`, if it has the most business risk, most fields, or highest approval sensitivity

## Delivery Phases

### Phase 1: Framework Spine

- create document definition type
- create registry loader
- create schema-driven form renderer
- create assistant state model
- create validation pipeline

### Phase 2: First Vertical Slice

- choose one document type
- encode exact fields
- connect source documentation
- add draft preview
- implement submission or draft-save flow

### Phase 3: Generalize

- add second and third document types
- factor out shared field groups
- harden validation and error recovery

### Phase 4: Production Safety

- audit logging
- submission confirmation rules
- role-based restrictions
- retry and failure handling

## Risks To Surface Early

### Missing canonical field schema

If fields only exist in documentation or UI screenshots, you do not have a stable source of truth.

### Inconsistent document semantics

If Prime Contract, Commitment, and RFI use different naming or business rules for similar fields, the registry must normalize that explicitly.

### Over-customized UI

If each document gets its own custom component tree, the framework will collapse back into duplicated product work.

### Unsafe writes

If the assistant can submit records directly, sensitive actions need explicit confirmation and clear audit history.

## Recommended Next Step

Use the custom workflow:

`document-assistant-framework`

Then use the resulting approved plan to drive implementation with:

`archon-feature-development`
