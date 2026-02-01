# Shape Inference

**Status:** Specified
**Priority:** Medium
**Dependencies:** See document content

This document specifies shape inference for deriving schema information from
runtime data.

## Goals

- Infer field types from existing data.
- Detect inconsistent shapes across documents.
- Provide hints for migrations and schema validation.

## Inference Rules

- Integer vs float: prefer `int64` if all values are integers.
- Nullability: field is nullable if any row contains null or missing value.
- Arrays: homogeneous element types only in v1.
- Objects: fields are merged; conflicts become `json`.

## Output

The inference engine produces a report:

```text
{
  table: "projects",
  fields: {
    name: "string",
    budget: "int64",
    metadata: "json"
  }
}
```

## Usage

- Used by schema linting tools.
- Optional warnings in admin API.
