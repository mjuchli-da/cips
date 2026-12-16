# CIP-XXXX: Clear Signing

<pre>
 CIP: TBD
 Title: Clear Signing
 Author: Marc Juchli (Digital Asset), Alex Munch-Hansen (Blockdaemon)
 Status: Draft
 Type: Standards Track
 Created: 2026-11-23
 Approved: TBD
 License: CC0-1.0
 Post-History: TBD
</pre>

## Abstract

This proposal defines two artifacts that together make Canton transactions readable at the moment they are signed:

- The **Clear Signing Descriptor**, a JSON document that binds one Daml template to human-readable intent, typed fields, and deterministic formatting rules. It is validated by the JSON Schema [`canton-clear-signing.schema.json`](https://github.com/canton-network/wallet/blob/main/api-specs/clear-signing/0.1.0/canton-clear-signing.schema.json), version `0.1.0`.
- The **`ClearSigner` interface**, takes a prepared transaction, the hash the user is asked to approve, and any number of descriptors, and returns one description per root node of the transaction.

A wallet applies descriptors to a prepared transaction and shows what the user is authorizing instead of package identifiers, choice names, and raw arguments. Every displayed value is read from the transaction, and the description is produced only when the transaction bytes hash to the value that will be signed. A descriptor does not change transaction semantics, authorize anything, or replace cryptographic verification.

## Copyright

This CIP is licensed under CC0-1.0: [Creative Commons CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## Motivation

A Canton prepared transaction is a tree of nodes: contract creates, choice exercises, fetches, and rollbacks. It is precise and machine-readable, but it is not self-explanatory. A wallet that shows it as it is asks the user to review implementation details, and the user signs a hash of those details.

Typed data, even with its type description, is not enough to display:

- **Names are developer-oriented.** `TransferFactory_Transfer` identifies a choice. It does not tell a user that they are sending money.
- **Types are primitive.** A `Numeric` can be an amount, a rate, or a count. A `Time` can be a deadline or an expiry. Nothing in the type says which.
- **Meaning can live outside the arguments.** An `Accept` choice often takes no argument. What is accepted, and from whom, is in the contract being exercised, which the exercise node refers to only by contract ID.
- **Relevant values are deeply nested.** They sit inside records, optionals, lists, and text maps, and the same choice name can have different argument shapes in different versions of an interface.
- **What is read is not what is signed.** The signer signs a hash. A description is worth something only if it is demonstrably derived from the bytes behind that hash.

A wallet could hard-code knowledge of each application, but that couples wallet releases to application releases and does not scale. This CIP instead lets the publisher of a template describe it once, in a document that any wallet can apply. For example, the exercise of `TransferOffer_Accept` on a contract is shown as:

> Accept 12.5000000000 USD from alice::1220…

with rows for the amount, the unit, the sender, the receiver, and the expiry, none of which appear in the choice argument.

The descriptor is independent of any wallet, transport, or transaction. It describes how to present a transaction. It does not say whether the transaction is authorized, safe, or semantically correct.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in RFC 2119.

### Overview

A wallet turns `(payload, descriptors)` into a description in the following steps. Each step is specified in the section named for it.

### Definitions

| Term | Definition |
| --- | --- |
| Prepared transaction | The transaction presented for signing, as returned by the Ledger API `/v2/interactive-submission/prepare`. It is the only source of displayed values. |
| Root | A node at the top level of a prepared transaction. Descriptors word roots. Every other node is a child, a consequence of its root's choice. |
| Template identity | The triple `packageId`, `moduleName`, `entityName`. |
| Descriptor | A JSON document that binds display definitions to one template identity. |
| Operation | The description of one root: a sentence, rows, and a status. |
| Wallet | Software that applies descriptors to a prepared transaction and presents the result for approval. Its packaging is out of scope. Its interpretation and fallback behavior are not. |
| Safe fallback | What is shown when a descriptor, operation, or field cannot be interpreted or trusted: the operation stays visible, a generic sentence built from the transaction replaces the descriptor's wording, and the limit of the interpretation is explicit. |

### The descriptor document

A descriptor is one JSON object with a `$schema` key, an optional `$comment`, and four sections. No other top-level member is allowed.

| Member | Required | Purpose |
| --- | --- | --- |
| `$schema` | Yes | The `$id` of the schema the descriptor was authored against. |
| `$comment` | No | A note for a person. It has no effect on interpretation, but it is signed. |
| `context` | Yes | Binds the descriptor to one template. |
| `metadata` | Yes | The descriptor's own version, publisher, name, and enum tables. |
| `display` | Yes | How the roots of the bound template are worded. |
| `signatures` | No | Signatures over the rest of the document. |

```json
{
  "$schema": "<schema $id>",
  "context": { "preparedTransaction": { "template": { "packageId": "…", "moduleName": "…", "entityName": "…" } } },
  "metadata": { "version": "1.0.0", "publisher": "…", "name": "…", "enums": { "…": { "…": "…" } } },
  "display": {
    "formats": {
      "create": { "intent": "…", "interpolatedIntent": "…", "fields": [ { "path": "…", "label": "…", "format": "…" } ] },
      "exercises": [ { "choice": "…", "interface": { "moduleName": "…", "entityName": "…" }, "intent": "…", "fields": [] } ]
    }
  },
  "signatures": [ { "scheme": "ed25519", "publicKey": "…", "signature": "…" } ]
}
```

#### Encoding and schema versions

A descriptor MUST be I-JSON (RFC 7493): no duplicate member names at any level, well-formed Unicode, and numbers an IEEE 754 double represents. Because a descriptor is signed as text and a duplicate member name is visible only there, a wallet receives descriptors as text. A wallet MUST NOT apply Unicode normalization to the document or to any text read from it.

Each schema version is an immutable JSON Schema 2020-12 document at `api-specs/clear-signing/<version>/`. Its `$id` is the identity of that version, and a descriptor names it in `$schema`. A wallet reads `$schema` before anything else. A descriptor whose `$schema` is missing or names a schema the wallet does not support MUST be ignored, which is not the same as being invalid: it binds to nothing, so the root it would have worded is `undescribed` and shown through the safe fallback. A list of descriptors can therefore mix schema versions, and ignoring fails closed.

The schema version and the descriptor's own `metadata.version` are independent.

#### `context`

`context` has exactly one member, whose name is the kind of binding. A descriptor for another kind of signing payload would use a member of its own. The only binding defined here is `preparedTransaction`, which holds a `template`:

```json
"context": {
  "preparedTransaction": {
    "template": {
      "packageId": "c5203dee918350373a993328e345872113bd5f8c8f0f51967014d813e583ae66",
      "moduleName": "Splice.ExternalPartyAmuletRules",
      "entityName": "ExternalPartyAmuletRules"
    }
  }
}
```

`packageId` is 64 lowercase hex digits, `moduleName` is the dotted Daml module name, and `entityName` is the template name in that module.

A descriptor binds to a root when all three values equal the root's template identity. The comparison is exact. A wallet MUST NOT select a descriptor by template name, package name, or a publisher-provided label, because different packages can reuse module and entity names, and a new package version has a new package ID. A descriptor that binds to no root is ignored, including one for a template that occurs only as a child. At most one descriptor can bind a template: if a second binds the same triple, the root is `invalid` and neither descriptor is used.

The format does not name a synchronizer. It is read from the transaction, so a descriptor is reusable across synchronizers.

#### `metadata`

| Key | Required | Meaning |
| --- | --- | --- |
| `version` | Yes | The descriptor's version, as semver. |
| `publisher` | Yes | The publisher the descriptor claims. |
| `name` | Yes | A human-readable name. |
| `url` | No | A URI with more information about the publisher or application. |
| `enums` | No | Named tables for the `enum` format. |

Metadata MUST NOT be treated as trusted because it is present. `publisher` is a claim, and whether it is true depends on signature verification and the wallet's trust policy.

An enum table maps a Daml constructor name to the text shown, and is referred to as `$.metadata.enums.NAME`. It has at least one entry. Its keys are the constructor names of an enum, the constructor names of variant constructors without a payload, or the strings `true` and `false` for a `Bool`.

#### `display`

`display` holds `formats`. The extra level leaves room for sibling members, such as shared definitions, in a later schema version without breaking existing descriptors.

`display.formats` has two members, and at least one MUST be present:

- `create`: one operation, used when a root creates the bound template.
- `exercises`: one or more entries, used when a root exercises a choice on the bound template.

An **operation** has:

| Key | Required | Meaning |
| --- | --- | --- |
| `intent` | Yes | A sentence describing the operation. It contains no `{` or `}`. |
| `interpolatedIntent` | No | The same sentence with `{path}` placeholders for values. |
| `fields` | No | The ordered rows shown with the sentence. |

A **field** has:

| Property | Required | Meaning |
| --- | --- | --- |
| `path` | Yes | The value to show, as defined under [Paths](#paths). A path MUST NOT be declared twice in one operation. |
| `label` | No | The text shown before the value. Defaults to the path. |
| `format` | No | How the value is shown. Defaults to `raw`. See [Formats](#formats). |
| `params` | With `enum` | Allowed only with `enum`, where it is required. Its one member, `$ref`, names the table, as in `{ "$ref": "$.metadata.enums.commitment" }`. |
| `optional` | No | Whether the value may be `None`. See [Optional values](#optional-values). |

All display text, which is every label, intent, enum entry, `publisher`, and `name`, MUST contain a non-whitespace character.

##### Exercise entries and interfaces

An exercise entry is an operation with a `choice`, the exact choice name, and an optional `interface` with `moduleName`, `entityName`, and optionally `packageId`.

Interfaces matter because Canton choices are often reached through them. A root exercising `TransferFactory_Transfer` carries the template of the contract it acts on, such as `ExternalPartyAmuletRules`, and names the interface in its interface ID. One choice name can also exist in several interface versions with different argument shapes: the V1 and V2 transfer factories of the token standard have the same choice name, and in V1 the `sender` is a party while in V2 it is an account whose `owner` is an optional party. A template's descriptor therefore needs one entry per interface.

A wallet selects the entry for an exercise root as follows:

1. The entry whose `choice` equals the exercised choice and whose `interface` names the root's interface, with a `packageId` that, when set, equals the root's. An entry that sets `packageId` is preferred to one that does not.
2. Otherwise, the entry for that choice without an `interface`.
3. An entry with an `interface` never matches a root exercised through another interface, or through none.

No two entries may share a choice and the same interface. A `packageId` is part of that identity, so one entry may pin a package and another may omit it. A root that no entry words is `undescribed`.

#### Paths

A path names the value a field shows. Its root says where it starts.

| Root | Meaning |
| --- | --- |
| `#.` | The create argument of a create, or the choice argument of an exercise. |
| `@.contract.` | The create argument of the contract an exercise acts on. Exercises only. |
| `@.` followed by a container name | A value of the node itself, under Canton's names. No further steps. |
| `$.` | A path into the descriptor, used only in `params.$ref`. It is not a field path. |

The container names are:

| Name | Create | Exercise | Meaning |
| --- | --- | --- | --- |
| `@.contractId` | yes | yes | Contract ID of the created or exercised contract. |
| `@.signatories` | yes | yes | Signatories of the contract. |
| `@.stakeholders` | yes | yes | Stakeholders of the contract. |
| `@.synchronizerId` | yes | yes | Synchronizer of the prepared transaction. |
| `@.actAs` | yes | yes | Parties the transaction is submitted as. |
| `@.actingParties` | no | yes | Parties acting on the choice. |
| `@.choiceObservers` | no | yes | Observers of the choice. |
| `@.consuming` | no | yes | Whether the choice archives the contract. |

A party list is shown with `raw`.

After `#.` or `@.contract.` comes a name, then any number of steps:

```text
path      = data | container
data      = ("#." | "@.contract.") name step*
step      = "." name | "[" key "]" | "[]" | "[" int "]" | "[" int? ":" int? "]"
name      = a letter or underscore, then letters, digits or underscores
key       = a JSON string literal
int       = "0", or an optional "-" then a digit from 1 to 9, then digits
container = "@." followed by a container name
```

| Step | Selects |
| --- | --- |
| `.name` | A record field by label, or the payload of the variant constructor of that name. A different constructor fails the field. |
| `["key"]` | An entry of a text map. |
| `[n]`, `[-n]` | Element `n` of a list, counting from 0, or the `n`th from the end. Outside the list the field fails. |
| `[]` | Every element of a list. |
| `[a:b]` | Elements from `a` up to but not including `b`. A bound left out is the start or end, a negative bound counts from the end, and bounds are clamped. `[:]` is not a step. |
| `.length` (final step) | The number of elements of a list or text map, as an integer. |

A list step follows the previous step directly, as `#.legs[0]` and never `#.legs.[0]`, and applies to lists only. A path without a root is rejected.

The following illustrative choice argument, shown as JSON for readability with a `Some` written as its value and a `None` as `null`, demonstrates the steps. It is not a wire format.

```json
{
  "transfer": {
    "receiver": "bob::1220…", "amount": "12.5000000000", "memo": null,
    "instrumentId": { "admin": "dso::1220…", "id": "Amulet" },
    "meta": { "values": { "note": "lunch" } }
  },
  "legs": [
    { "amount": "1.0000000000" }, { "amount": "2.0000000000" }, { "amount": "3.0000000000" }
  ]
}
```

| Path | Result |
| --- | --- |
| `#.transfer.instrumentId.id` | `Amulet` |
| `#.transfer.meta.values["note"]` | `lunch` |
| `#.transfer.memo` | `None` |
| `#.legs[-1].amount` | `3.0000000000` |
| `#.legs[3]` | Fails the field: index 3 is outside a list of three. |
| `#.legs.length` | `3` |
| `#.legs[].amount` | Three values, one row each. |
| `#.legs[:-1]` | The first two legs. |
| `transfer.amount`, `#.legs.[0]` | Rejected: no root; a list step after a dot. |

A path with `[]` or a slice selects several values and gives one row per value. It cannot be a placeholder, because a placeholder is replaced by exactly one value. `[n]` and `[-n]` select one value and can be.

##### Optional values

`Some` is unwrapped at every step, list elements included. `None` at any step makes the whole value `None`. The ledger omits a trailing `None` field of a record, so a field that is absent from the record is treated as `None`, and a mistyped path looks the same.

`None` fails the field unless the field has `"optional": true`, in which case it is shown as the word `None`. A `Some` is shown with the field's format. For a path that selects several values, the flag applies to each element. A flag, rather than a format of its own, keeps each field to exactly one format.

##### The exercised contract

An exercise node carries the contract ID of the contract it acts on, not the contract. The wallet reads it from the prepared transaction's input contracts and from contracts created within the transaction, so that a transaction can create a contract in one root and exercise it in the next. The contract's package name, module, and entity MUST equal the exercise's. Its package ID MAY differ, because a package upgrade keeps the package name and changes the package ID. A contract that is missing, occurs more than once, or is of another template makes the root `indescribable`. The other roots are still described.

#### Formats

A format is defined on Daml value kinds. It accepts only the kinds named for it, never coerces another kind, and fails the field on a mismatch. Formatting is deterministic.

| Format | Accepts | Shown as |
| --- | --- | --- |
| `string` | `Text` | A JSON string literal in double quotes, so the text cannot pass as the descriptor's own wording: `"Lunch"`. |
| `number` | `Int64`, `Numeric` | An `Int64` as a canonical decimal. A `Numeric` as the ledger writes it, with at most 38 digits and at most 37 after the point: `12.5000000000`. |
| `boolean` | `Bool` | `true` or `false`. |
| `party` | `Party` | The party ID in full, if it is 1 to 255 letters, digits, colons, minuses, and underscores. A space is legal on the ledger but fails the field, so a party cannot extend a sentence. |
| `contractId` | `ContractId` | The contract ID in full. |
| `dateTime` | `Time`, `Date` | A `Time` as an ISO 8601 UTC timestamp, with microseconds only when non-zero: `2026-11-16T16:29:56Z`. A `Date` as `YYYY-MM-DD`. A value outside Daml's range fails the field. |
| `duration` | `DA.Time.Types:RelTime` | Days, hours, minutes, and seconds: `1d 2h 0.5s`. |
| `enum` | Enum constructor, payloadless variant constructor, `Bool` | The text of the table named by `params.$ref`. A value missing from the table fails the field. |
| `raw` | Any | A record as a JSON object in field order, with a field of empty label keyed by its position. A list as an array. A text map as an object, and a general map as an array of pairs. A variant as an object keyed by its constructor. `None` as `null`, `Some` unwrapped, a `RelTime` as a duration, `Unit` as `()`. `Text` as a JSON string literal, and other scalars as they are, or as JSON strings inside a composite. Every entry is written, so a duplicate key is shown twice and never merged. |

A wallet MUST NOT silently coerce a value or drop semantically relevant information. Party identifiers and contract IDs MUST stay distinguishable from arbitrary text, without implying that they have been verified or resolved.

New formats are introduced only by a new schema version, which defines their input kinds, parameters, rendering, and failure behavior. A descriptor naming an unsupported format violates the schema, and the root it would word is `invalid`.

##### Text that reaches the user

Every string shown is escaped when it is shown, rather than rejected when the descriptor is read. The following are shown as `\u{…}`: control, format, line-separator, paragraph-separator, private-use, and unassigned code points; default-ignorable code points such as zero-width characters and the Hangul fillers; the blank Braille cell U+2800; and every nonspacing or enclosing mark after the second in a run. This applies equally to the descriptor's wording and to values and names read from the transaction. Characters that merely look like others, such as a Cyrillic `С` in `USDС`, are not flagged.

#### Interpolated intent

`interpolatedIntent` embeds formatted values in a sentence that reads as one natural statement, which suits devices with little screen. A value is written `{path}`, and `{{` and `}}` are literal braces. Each placeholder MUST equal the `path` of a field of the same operation that selects exactly one value, and the wallet formats it with that field's format, so the sentence cannot say something the rows do not. When `interpolatedIntent` is absent, the wallet shows `intent` and still resolves the fields.

For the field list `#.transfer.amount` (`number`), `#.transfer.instrumentId.id` (`string`), and `#.transfer.receiver` (`party`), the intent `Send {#.transfer.amount} {#.transfer.instrumentId.id} to {#.transfer.receiver} {{via the registry}}` is shown as:

> Send 12.5000000000 "Amulet" to bob::1220… {via the registry}

`Send {#.transfer.memo}` (no such field), `Send {#.legs[].amount}` (several values), and `Send {amount}` (no root) are invalid.

When a placeholder cannot be filled, the wallet MUST NOT fall back to the static `intent`. A sentence is read as the statement of what will happen. If the descriptor's wording does not fit the transaction, "Accept a transfer offer" would be a confident claim about a transaction the descriptor failed to read. The operation is instead `unfilled`.

#### Signatures

`signatures` is an optional array. Each entry signs the descriptor with the top-level `signatures` member removed, so entries are independent of each other and of their order. Omitting the member and sending an empty array both mean the descriptor is unsigned.

To sign:

1. Parse the document as I-JSON.
2. Remove the top-level `signatures` member.
3. Serialize the result with the JSON Canonicalization Scheme (RFC 8785) and encode it as UTF-8.
4. Sign those bytes. If `hashAlgorithm` is given, hash them first. No algorithm is defined, so a signature that sets it does not verify.

`$schema` and `$comment` are part of the signed message, so a change to the schema version, the template binding, the metadata, or any display definition is detectable.

An entry has `scheme`, `signature`, and `publicKey`, and optionally `hashAlgorithm`:

```json
{ "scheme": "ed25519", "publicKey": "<padded base64, 32 bytes>", "signature": "<padded base64, 64 bytes>" }
```

`ed25519` is the only scheme defined. It follows RFC 8032.

Verification and trust are separate decisions. A valid signature establishes that a holder of the key signed these bytes. It does not establish that the wording is right or that `publisher` is true. Whether the signer is trusted is the wallet's policy and is not part of the format: it may be a list of trusted keys, "at least one trusted signature", "M of N", or a curated registry. Key rotation, revocation, and expiry need an explicit policy and are not defined here.

#### Rules beyond the schema

JSON Schema cannot express every rule. A wallet MUST also enforce:

| When | Rule |
| --- | --- |
| Before the schema | The document is I-JSON, and no normalization is applied. |
| After the schema | Every path follows the grammar. The schema checks only a path's root and which container names a create may use. |
| | A path is declared once per operation. |
| | `interpolatedIntent` has balanced `{path}` placeholders and `{{`/`}}` escapes, and every placeholder equals the path of a field of its operation that selects one value. |
| | Every `params.$ref` names a table in `metadata.enums`. |
| | No two exercise entries share a choice and an interface. |

A descriptor that violates a rule and still names a root's template leaves that root `invalid`. The other roots are still described.

### The `ClearSigner` interface

The interface is transport-neutral, so that a wallet and the code that consumes its result depend on a shared contract and not on each other. It is published as `core/clear-signing-lib` in the Canton wallet repository.

```typescript
interface ClearSigner {
    clearSign(request: ClearSignRequest): Promise<ClearSigningResult>
}

interface ClearSignRequest {
    payload: SigningPayload
    descriptors: readonly string[] // descriptor documents, as JSON text
}

enum SigningPayloadKind {
    CantonPreparedTransaction = 'canton-prepared-transaction',
}

type SigningPayload = {
    kind: SigningPayloadKind.CantonPreparedTransaction
    preparedTransaction: string // base64, as /v2/interactive-submission/prepare returns it
    preparedTransactionHash: string // base64 of the digest the user is asked to approve
    hashingSchemeVersion: HashingSchemeVersion // as prepare returns it
}

type HashingSchemeVersion =
    | 'HASHING_SCHEME_VERSION_V2'
    | 'HASHING_SCHEME_VERSION_V3'
    | 'HASHING_SCHEME_VERSION_V4'

interface TemplateRef {
    packageId: string
    moduleName: string
    entityName: string
}
```

`kind` tells payloads apart, and further kinds may be added. The package also exports `SUPPORTED_SCHEMA_VERSIONS`, the schema versions an implementation can read, and `schemaId(version)`, the `$id` of a version. Adding a version to the list is a minor release of the package and removing one is a major release.

#### Binding to the hash

The signing provider signs a hash, not words. A wallet MUST therefore describe a transaction only if the bytes hash to `preparedTransactionHash` under `hashingSchemeVersion`, computed by the wallet itself. It MUST also reject bytes with fields it does not know, because they could carry content the user is never shown. When the user approves, the wallet MUST submit the hash it checked.

`clearSign` rejects with a `ClearSigningError` carrying one of these codes, checked in this order:

| Code | Meaning |
| --- | --- |
| `UNSUPPORTED_PAYLOAD` | The payload `kind`, or a version it names such as `hashingSchemeVersion`, is not supported. |
| `HASH_MISMATCH` | The bytes do not hash to the hash they carry. |
| `HASH_UNVERIFIABLE` | The bytes cannot be hashed, so the hash cannot be checked. |
| `MALFORMED_PAYLOAD` | The bytes hash correctly but cannot be read. |

With the first three, a description would not be bound to what is signed, so the wallet MUST disable approval. With the last, the hash is confirmed and only the description is missing. Everything else is reported per operation, so one bad descriptor does not stop the other roots from being described.

Under `HASHING_SCHEME_VERSION_V4`, the hash also covers the `external_call_results` of each exercise node. No path reaches them. Like child nodes, they are taken as worded by the root's descriptor.

#### Result

```typescript
interface ClearSigningResult {
    operations: OperationDescription[] // one per root node, in root order
}

type OperationDescription = {
    status: OperationStatus
    intent: string
    fields: DescribedField[]
    reason?: string
    descriptor?: { name: string; version: string; publisher: string; url?: string }
} & (
    | { kind: 'create'; template: TemplateRef }
    | { kind: 'exercise'; template: TemplateRef; choiceId: string; interface?: TemplateRef }
    | { kind: 'other'; template?: TemplateRef }
)

type DescribedField =
    | { label: string; value: string }
    | { label: string; error: string }

type OperationStatus =
    | 'described' | 'unfilled' | 'undescribed'
    | 'unverified' | 'invalid' | 'indescribable'
```

`kind`, `template`, and for an exercise `choiceId` and `interface`, are read from the transaction, so a descriptor cannot change which action is reported. `intent`, `fields`, and `descriptor` come from the bound descriptor, except that `intent` is generic whenever the status is not `described`. The generic intent is `Create <module>:<entity>`, `Exercise <choice> on <module>:<entity>`, or a generic sentence naming the node type for `other` roots, built from the transaction. `descriptor` is present only when a trusted, valid descriptor is bound.

A field gives one row. A field whose path selects several values gives one row per value, in list order, labelled with the field's label and the element's index in each list it was selected from, such as `Amount [0]` or `Amount [0][2]`. When such a path selects nothing, the field gives one row whose value is `[]`. One failed element does not fail the others. A row error leaves the operation `described`.

| `status` | Meaning |
| --- | --- |
| `described` | `intent` is the interpolated intent, or the stable intent when there is none. `fields` holds the rows. |
| `unfilled` | The descriptor is trusted and valid, and has an interpolated intent, but a placeholder's field has no value. `intent` is a generic sentence saying that the descriptor does not match the transaction, `reason` names each failed placeholder, and the rows list what resolved and what failed. |
| `undescribed` | No descriptor words the root: none binds, or the bound one has no matching entry. `fields` is empty. |
| `unverified` | The descriptor bound to the root is not trusted. `fields` is empty, `descriptor` is absent, and `reason` says why. The descriptor's wording is not shown. |
| `invalid` | The descriptor bound to the root is not valid, or more than one binds. `fields` is empty, `descriptor` is absent, and `reason` says why. |
| `indescribable` | The root cannot be worded: it is not a create or an exercise, or the contract an exercise acts on cannot be read. `fields` is empty and `reason` says why. |

Signatures are checked before the document is validated, so an unsigned descriptor is `unverified` even when it is also malformed.

A consumer treats a description as **complete** when every operation is `described`, no row has an `error`, and every `kind` and `status` is one the consumer knows. More kinds and statuses may be added, so an unknown value makes a description incomplete.

#### Wallet behavior

A transaction can carry several roots. The result has one operation per root, in root order, and a wallet MUST show every one. Whether to join their sentences is its choice. Failure on one operation MUST NOT hide that operation or any other, and unknown or unsupported operations MUST stay visible through the safe fallback. A wallet MUST NOT invent a value.

When a description is not complete, the wallet MUST make that visible and SHOULD require an extra step before approval, such as a confirmation after reviewing the raw transaction.

### Worked examples

Party identifiers and hashes are shortened with `…` for readability. A wallet MUST be able to show them in full.

#### A create and an exercise: `Ping`

The built-in `Ping` template has a create and a choice, `Respond`, that takes no argument. The descriptor describes both. In `Respond`, nothing in the choice argument says what is answered, so the values come from the exercised contract.

```json
{
  "$schema": "https://raw.githubusercontent.com/canton-network/wallet/main/api-specs/clear-signing/0.1.0/canton-clear-signing.schema.json",
  "context": {
    "preparedTransaction": {
      "template": {
        "packageId": "de2cc2f90eb523414ff54e899951dadd8789a4c07e0f71f6d6c9eaf57d412a54",
        "moduleName": "Canton.Internal.Ping",
        "entityName": "Ping"
      }
    }
  },
  "metadata": { "version": "1.0.0", "publisher": "Blockdaemon", "name": "Canton ping" },
  "display": {
    "formats": {
      "create": {
        "intent": "Ping",
        "interpolatedIntent": "Ping {#.id} from {#.initiator} to {#.responder}",
        "fields": [
          { "path": "#.id", "label": "Ping ID", "format": "string" },
          { "path": "#.initiator", "label": "Initiator", "format": "party" },
          { "path": "#.responder", "label": "Responder", "format": "party" }
        ]
      },
      "exercises": [
        {
          "choice": "Respond",
          "intent": "Respond to ping",
          "interpolatedIntent": "Respond to ping {@.contract.id} from {@.contract.initiator}",
          "fields": [
            { "path": "@.contract.id", "label": "Ping ID", "format": "string" },
            { "path": "@.contract.initiator", "label": "Initiator", "format": "party" }
          ]
        }
      ]
    }
  }
}
```

Applied to a transaction whose only root creates a `Ping`, `clearSign` returns:

```json
{
  "status": "described",
  "kind": "create",
  "template": { "packageId": "de2cc2f9…2a54", "moduleName": "Canton.Internal.Ping", "entityName": "Ping" },
  "intent": "Ping \"04d887dd-15b8-4954-8b79-a853811ce7cf\" from v1-01-alice::1220ee26…f289 to v1-01-alice::1220ee26…f289",
  "fields": [
    { "label": "Ping ID", "value": "\"04d887dd-15b8-4954-8b79-a853811ce7cf\"" },
    { "label": "Initiator", "value": "v1-01-alice::1220ee26…f289" },
    { "label": "Responder", "value": "v1-01-alice::1220ee26…f289" }
  ],
  "descriptor": { "name": "Canton ping", "version": "1.0.0", "publisher": "Blockdaemon" }
}
```

Note that the text value is quoted by `string`, so it cannot pass as part of the descriptor's wording.

#### Interface-qualified token standard choices

The factory contract `ExternalPartyAmuletRules` implements the V1 and V2 token standard interfaces of CIP-0056. The descriptor below gives `TransferFactory_Transfer` one entry per interface, because the argument shapes differ, and words the V2 `AllocationFactory_Allocate`. It combines a contract path (`@.contract.dso`), a count (`.length`), optionals, an enum table, and `raw` for values shown whole. It is shortened: the reference descriptor also shows executors, input holdings, and the choice context.

```json
{
  "$schema": "https://raw.githubusercontent.com/canton-network/wallet/main/api-specs/clear-signing/0.1.0/canton-clear-signing.schema.json",
  "context": {
    "preparedTransaction": {
      "template": {
        "packageId": "c5203dee918350373a993328e345872113bd5f8c8f0f51967014d813e583ae66",
        "moduleName": "Splice.ExternalPartyAmuletRules",
        "entityName": "ExternalPartyAmuletRules"
      }
    }
  },
  "metadata": {
    "version": "1.0.0",
    "publisher": "Blockdaemon",
    "name": "Amulet rules for external parties",
    "enums": {
      "commitment": {
        "true": "Committed: cannot be withdrawn before the settlement deadline",
        "false": "Not committed: can be withdrawn at any time"
      }
    }
  },
  "display": {
    "formats": {
      "exercises": [
        {
          "choice": "TransferFactory_Transfer",
          "interface": { "moduleName": "Splice.Api.Token.TransferInstructionV1", "entityName": "TransferFactory" },
          "intent": "Request a transfer",
          "interpolatedIntent": "Request a transfer of {#.transfer.amount} {#.transfer.instrumentId.id} from {#.transfer.sender} to {#.transfer.receiver}. What the receiver does with it depends on the transfer's metadata",
          "fields": [
            { "path": "#.transfer.amount", "label": "Requested amount", "format": "number" },
            { "path": "#.transfer.instrumentId.id", "label": "Instrument", "format": "string" },
            { "path": "#.transfer.instrumentId.admin", "label": "Instrument admin", "format": "party" },
            { "path": "#.transfer.sender", "label": "From", "format": "party" },
            { "path": "#.transfer.receiver", "label": "To", "format": "party" },
            { "path": "#.transfer.meta.values", "label": "Metadata, which the receiver may act on", "format": "raw" }
          ]
        },
        {
          "choice": "TransferFactory_Transfer",
          "interface": { "moduleName": "Splice.Api.Token.TransferInstructionV2", "entityName": "TransferFactory" },
          "intent": "Request a transfer",
          "interpolatedIntent": "Request a transfer of {#.transfer.amount} {#.transfer.instrumentId.id} from {#.transfer.sender.owner} to {#.transfer.receiver.owner}. What the receiver does with it depends on the transfer's metadata",
          "fields": [
            { "path": "#.transfer.amount", "label": "Requested amount", "format": "number" },
            { "path": "#.transfer.instrumentId.id", "label": "Instrument", "format": "string" },
            { "path": "#.transfer.instrumentId.admin", "label": "Instrument admin", "format": "party" },
            { "path": "#.transfer.sender.owner", "label": "From", "format": "party", "optional": true },
            { "path": "#.transfer.receiver.owner", "label": "To", "format": "party", "optional": true },
            { "path": "#.transfer.sender", "label": "From account", "format": "raw" },
            { "path": "#.transfer.receiver", "label": "To account", "format": "raw" },
            { "path": "#.transfer.meta.values", "label": "Metadata, which the receiver may act on", "format": "raw" }
          ]
        },
        {
          "choice": "AllocationFactory_Allocate",
          "interface": { "moduleName": "Splice.Api.Token.AllocationInstructionV2", "entityName": "AllocationFactory" },
          "intent": "Allocate funds for a settlement",
          "interpolatedIntent": "Allocate funds at {@.contract.dso} for settlement {#.settlement.id} of {#.allocation.transferLegSides.length} legs, authorized by {#.allocation.authorizer.owner}. {#.allocation.committed}",
          "fields": [
            { "path": "@.contract.dso", "label": "Amulet administrator", "format": "party" },
            { "path": "#.settlement.id", "label": "Settlement", "format": "string" },
            { "path": "#.allocation.transferLegSides.length", "label": "Number of legs", "format": "number" },
            { "path": "#.allocation.authorizer.owner", "label": "Authorizer", "format": "party", "optional": true },
            { "path": "#.allocation.authorizer", "label": "Authorizer account", "format": "raw" },
            { "path": "#.allocation.transferLegSides", "label": "Legs", "format": "raw" },
            { "path": "#.allocation.committed", "label": "Commitment", "format": "enum", "params": { "$ref": "$.metadata.enums.commitment" } },
            { "path": "#.allocation.settlementDeadline", "label": "Settlement deadline", "format": "dateTime", "optional": true }
          ]
        }
      ]
    }
  }
}
```

Applied to a captured two-leg allocation, the wallet shows:

> Allocate funds at DSO::1220d47f…9b8f for settlement "capture-multileg" of 2 legs, authorized by bd::12208b49…7fd. Committed: cannot be withdrawn before the settlement deadline

The sentence states how many legs there are, and the row `Legs` shows each leg in full. A count is not a substitute for the legs it counts.

Entry selection follows the rules for exercise entries. A root exercising `TransferFactory_Transfer` through the V1 interface uses the first entry and one through the V2 interface the second. A root exercising it through any other interface is `undescribed`, because no entry without an interface exists.

#### Several roots and failure isolation

Three roots that one wallet user submits in one transaction, described with the descriptor above and an analogous one for the allocation template, give three operations:

1. Request a transfer of 1.0000000000 "Amulet" from bd::12208b49…d7fd to bd::12208f8e…1356. What the receiver does with it depends on the transfer's metadata
2. Allocate funds at DSO::1220d47f…9b8f for settlement "alloc-factory" of 1 legs, authorized by bd::12208b49…d7fd. Not committed: can be withdrawn at any time
3. Withdraw the allocation for settlement "alloc-live" of 1 legs, authorized by bd::12208b49…d7fd

The first two are exercises on `ExternalPartyAmuletRules`, and the third is an exercise on an allocation contract. The allocation contract that the second root creates is a child, so it has no sentence of its own: the sentence of its root words it.

If the descriptor for the third root were unsigned, the first two operations would be unchanged and the third would be `unverified`, with the generic intent `Exercise Allocation_Withdraw on Splice.AmuletAllocationV2:AmuletAllocationV2` and no rows. If its sentence referred to a field the transaction lacked, it would be `unfilled`.

### Compatibility

The format does not name a synchronizer. The synchronizer is read from the prepared transaction, so one descriptor is reused across synchronizers. See [`context`](#context).

Schema versions are immutable, and one list of descriptors may mix them. A wallet ignores a descriptor whose schema it does not support, so an older wallet fails closed on a newer document. See [Encoding and schema versions](#encoding-and-schema-versions).

### Limitations

A descriptor makes a transaction readable. It does not establish that the transaction is safe or correct. A wallet still validates and authorizes on its own, and it shows the limit of the interpretation.

| Limitation | What remains true |
| --- | --- |
| Descriptor availability | A root is worded only when a matching descriptor is trusted and valid. Otherwise it stays visible through the safe fallback. |
| Publisher trust | A valid signature shows who held the key. It does not show that the wording is accurate. |
| Semantic correctness | Display rules do not check Daml behavior. |
| Transaction context | Child nodes are worded only by the root whose choice created them. Under hashing scheme V4, `external_call_results` are covered the same way. |
| Unsupported operations | A root that is not a create or an exercise, or an exercise whose contract cannot be read, stays visible as `indescribable`. |
| Contract references | A contract ID is displayed as an identifier. Resolving it to another contract is deferred. See [Future Work](#future-work). |
| Wallet presentation | How rows are laid out is the wallet's choice. The interpretation, the statuses, and the fallback are specified. |

## API Evolution

This section defines how the Clear Signing Descriptor Schema evolves after this CIP is accepted.

### Versioning

The schema artifact defined by this CIP **MUST** be versioned. This CIP specifies schema `0.1.0`. Each published version is an immutable JSON Schema document whose `$id` is its identity, as defined under [Encoding and schema versions](#encoding-and-schema-versions). Artifacts are maintained in the `api-specs/clear-signing/` directory of the [Canton wallet repository](https://github.com/canton-network/wallet).

Descriptor authors **SHOULD** check that the schema version supports the features they use. A wallet **MUST** ignore a descriptor whose `$schema` it does not support.

Which schema versions the `ClearSigner` package can read is a property of that package. Adding a version to `SUPPORTED_SCHEMA_VERSIONS` is a minor release of the package, and removing one is a major release.

### Categories of Changes

Schema changes fall into three categories:

#### Editorial Changes

Clarifications, wording updates, and other non-semantic improvements **MAY** be made at any time. These changes neither require a new schema version nor a CIP amendment.

#### Non-Breaking Changes

Backward-compatible modifications, such as optional fields that do not affect existing behavior, **MAY** be introduced in coordination with other wallet providers and descriptor authors. Such changes **SHOULD** result in a new minor version of the schema artifact, but do not require an amendment to this CIP.

#### Breaking Changes

Modifications that alter existing semantics, remove functionality, or introduce new mandatory behavior **MUST** be treated as breaking. Breaking changes **REQUIRE** an amendment to this CIP and publication of a new minor version of the schema artifact.

### Guiding Principles

Evolution of the schema **SHOULD** prioritize:

- Long-term interoperability across independently written descriptors and the wallets that apply them
- Stability of published versions
- Minimization of breaking changes
- Predictable upgrade paths for implementers

This CIP governs the Clear Signing Descriptor Schema. Any change that alters normative behavior follows the process above.

## Rationale

### Alignment with existing ecosystem standards

[ERC-7730](https://eips.ethereum.org/EIPS/eip-7730) separates a clear-signing descriptor from the transaction: human-readable intent, field formatting, and interpolated summaries. [EIP-712](https://eips.ethereum.org/EIPS/eip-712) is the typed-data foundation that descriptor sits on. Other ecosystems, including Solana instructions and Cosmos SDK messages, use different transaction shapes and do not define this kind of descriptor.

A Canton prepared transaction is a tree of creates and exercises, identified by package, module, and entity, and a choice is often reached through an interface. This CIP keeps the ERC-7730 split and defines exact template identity, create and exercise matching on roots, interface-qualified choices, and a trust check that is not tied to one wallet or one distribution channel. Nested traversal and resolving contract references are deferred, as described under [Roots only, flat fields](#roots-only-flat-fields) and [Future Work](#future-work).

### Minimal but sufficient scope

The descriptor binds display definitions to one template identity and to the create and exercise roots of that template. Annotations integrated into the Daml language would couple presentation to the package that is signed. Embedding display metadata in Daml remains possible later. The `ClearSigner` interface applies descriptors and returns one description per root. It does not submit the transaction or decide that it is authorized.

### Exact binding and upgrades

A descriptor binds to a package ID, because a new package version can give the same fields a different meaning, and binding by name would let a descriptor written for one version word another. A publisher issues a new descriptor for an upgraded template. The exercised contract is the one place the package ID is not compared, because a contract created under an earlier package version is legitimately exercised under a later one.

### Roots only, flat fields

A descriptor words roots. A child node is worded by the descriptor of the root whose choice created it. This keeps the work of a wallet to one descriptor lookup per root, with no recursive resolution over a tree it may not be authorized to see in full. Constrained devices, such as hardware signers and small screens, show only so much, so fields are a flat list. How rows are laid out is the wallet's concern.

### No external data

A descriptor cannot resolve token tickers, names, or other external data. Such lookups would add a trust assumption and an opening for spoofed names. The cost is that an instrument identifier is only text chosen by whoever created it. Descriptors SHOULD therefore show the instrument administrator next to the instrument identifier.

### Signatures and trust

Signatures are embedded and optional in the format, and the trust decision belongs to the wallet. An embedded signature lets a descriptor be verified wherever it was fetched from, while leaving curation, registries, and key management to the ecosystem.

### Extensibility to other signing payloads

The interface tells payloads apart by `kind`, and the descriptor `context` has one member named for the kind of binding. A future payload, such as an off-ledger message to sign, adds a `kind` and a `context` member, and shares the payload-independent parts of the schema: `metadata`, enum tables, operations, fields, formats, and `signatures`.

### Internationalization

Localization is out of scope. All display strings are expected to be authored in English.

## Alternatives Considered

### Wallet-specific display logic

Each wallet could hard-code a mapping from templates and choices to human-readable descriptions.

**Advantages**

- The wallet controls presentation and validation.
- There is no descriptor to distribute or verify.

**Disadvantages**

- Every wallet implements the same mappings.
- A wallet release is coupled to each application release.
- A description written for one wallet does not travel to another.

A descriptor lets the publisher of a template describe it once, for any wallet.

### Raw prepared transaction display

A wallet could show the prepared transaction as structured data and nothing else.

**Advantages**

- There is no descriptor and no publisher to trust.
- The user sees the data that will be signed.

**Disadvantages**

- The user has to read package identifiers, choice names, and raw arguments.
- Values that matter are nested, and an `Accept` often carries none of them in the choice argument.

The raw transaction remains the inspection view and the safe fallback. It is the primary presentation when no trusted descriptor applies.

### Application-provided display strings

The application preparing the transaction could send a human-readable description beside it.

**Advantages**

- Simple for the application.
- The text can be specific to that application.

**Disadvantages**

- The text can describe a different transaction from the one that will be signed.
- There is no standard mapping from the text to the fields of the transaction.
- Integrity and trust need a separate mechanism.

A descriptor binds the wording to a template identity, and every displayed value is read from the transaction. The description is produced only when the transaction bytes hash to the value that will be signed.

### Adopting ERC-7730 unchanged

[ERC-7730](https://eips.ethereum.org/EIPS/eip-7730) already defines a portable clear-signing descriptor: intent, typed fields, interpolation, and a registry. That document describes Ethereum transactions. A Canton prepared transaction identifies a template by package, module, and entity, and a choice may be reached through an interface whose argument shape differs by version.

This CIP keeps the split between the transaction and a separate descriptor. It defines template identity, root matching, interface-qualified choices, and the formats a wallet applies. Nested traversal of child nodes, resolving a contract ID to another contract, and a shared registry are deferred. See [Future Work](#future-work).

## Security Considerations

A descriptor creates a risk surface in which a malicious or mistaken publisher can make an unsafe transaction look benign. Implementers should anticipate poisoning with well-formed but misleading wording, a compromised distribution channel that supplies altered descriptors, and a front end that prepares a different transaction from the one the user believes they are reviewing.

**Binding.** A sentence is meaningful only if it is derived from the bytes the user signs, which is why a wallet describes only on a hash match and refuses unknown fields. Descriptors bind by exact template identity, so a descriptor for one package cannot word a template of another.

**Descriptor poisoning.** A signature proves possession of a key and integrity of the document, not that the publisher is who `publisher` claims or that the wording is accurate. A wallet MUST NOT show the wording of a descriptor it cannot verify, and SHOULD NOT silently trust a test or example key. Keys have no expiry or revocation in this version, so a wallet with a list of trusted keys needs its own process for removing a compromised key. Misleading enum text is a form of poisoning and is covered by trust in the publisher. Curation and distribution are out of scope, but any registry MUST assume it will be targeted: it should require verifiable provenance, keep a tamper-evident history of submissions and revocations, tie authority over a template to the party that submits its descriptor, and use multi-party sign-off and monitoring.

**Omission.** Whoever trusts a descriptor accepts what it shows. A slice or index can show part of a list, and a count can say how many elements exist without showing them. Authors SHOULD show a list whole, for example with `raw`, wherever an omitted element could change what the user authorizes, and SHOULD pair a count with the elements it counts. Likewise a child node is worded only by its root's descriptor: if the descriptor says "Accept a transfer offer" and the choice also creates and archives other contracts, the user is told about the first and not the rest. A wallet cannot check this, so it is the author's responsibility, and a wallet MAY offer the raw transaction for inspection. The same holds for the `external_call_results` of scheme V4.

**Privacy.** Descriptors are public documents about templates and contain no transaction data. A wallet that fetches descriptors by template identity reveals to the source which templates a user's transactions involve, so it SHOULD prefer descriptors it already has or fetches through a channel it trusts. The format has no field that makes a wallet fetch more data from the ledger.

## Future Work

| Item | Deferred work |
| --- | --- |
| Contract reference resolution | A contract ID in an argument that is a node of the transaction, or is in its metadata, could resolve a descriptor for that contract's template and enrich the presentation. This needs a trust decision per descriptor, an authorization and privacy model for any lookup, and bounds on resolution. |
| Nested nodes | Wording child nodes with their own descriptors. |
| Parameterized formats | Format parameters beyond the `enum` table reference. |
| Variant format | A field that gives each variant constructor its own presentation. |
| Parsed interpolated intent | Letting a wallet highlight substituted values apart from the surrounding text. |
| Reuse | Including one descriptor in another, shared field definitions, and metadata constants. |
| Verifiable provenance | A registry-level model for keys: rotation, revocation, and expiry. |
| Discovery and distribution | How descriptors are published and retrieved. |

Discovery is independent of the descriptor format, and no single channel is required. Finding a descriptor does not make it trusted. Verification does. Possible mechanisms include a registry that indexes descriptors, a publisher endpoint, shipping descriptors with Daml packages or applications, and a wallet's own store.


## References

### Specifications

- [Canton Clear Signing Descriptor Schema 0.1.0](https://github.com/canton-network/wallet/blob/main/api-specs/clear-signing/0.1.0/canton-clear-signing.schema.json)
- [RFC 2119: Key words for use in RFCs](https://www.rfc-editor.org/rfc/rfc2119)
- [RFC 7493: The I-JSON Message Format](https://www.rfc-editor.org/rfc/rfc7493)
- [RFC 8032: Edwards-Curve Digital Signature Algorithm](https://www.rfc-editor.org/rfc/rfc8032)
- [RFC 8785: JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785)
- [CIP-0056: Canton Network Token Standard](../cip-0056/cip-0056.md)
- [CIP-0103: dApp Standard](../cip-0103/cip-0103.md)

### Reference Implementations

- `core/clear-signing-lib`: the `ClearSigner` interface, result types, and schema version constants.
- `core/clear-signing`: an implementation of `ClearSigner`. It trusts a descriptor only when it has at least one signature and every signature verifies against a key in a list built into the wallet, with no expiry or revocation. It ships a fixed, public test key to sign its own examples, and warns every user for as long as that key is trusted. These are choices of the implementation, not of this specification.

Both are in the [Canton wallet repository](https://github.com/canton-network/wallet).

### Related

- [ERC-7730: Clear signing format for Ethereum](https://eips.ethereum.org/EIPS/eip-7730)
- [EIP-712: Typed structured data hashing and signing](https://eips.ethereum.org/EIPS/eip-712)

## Change log

* **2026-11-23**: Initial draft of the proposal.
* **2026-12-08**: Restructured around the 0.1.0 descriptor schema and the `ClearSigner` interface, with verified examples.
* **2026-12-16**: Restored the compatibility, limitations, schema-evolution, and alternatives sections from the initial draft, aligned with the 0.1.0 specification.
