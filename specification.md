# Introduction

Agricultural operations routinely involve several software products and machine
platforms from different vendors: farm management information systems (FMIS),
machine manufacturer platforms, terminal software, and service providers. The
same real-world objects — the customers a contractor works for, the farms they
belong to, and the fields that are worked — are represented independently in each
of these systems. Today these representations drift apart: a field boundary
redrawn in one system is not reflected in the others, a new customer must be
entered by hand everywhere, and RTK-surveyed boundaries or guidance lines are
hard to move between products.

This document specifies the *Agriculture Masterdata Sync Protocol* (**AgmaSync**)<sup>1</sup>: a set
of data formats and operations enabling connected systems
exchange and continuously synchronize agricultural **master data** across the
agrirouter platform, bidirectionally, over an n:m network of applications.

<sup>1</sup>"**AgmaSync**", derives from **Ag**riculture **Ma**sterdata **Sync**hronization and echoes the ancient Greek word **agma** (ἆγμα), meaning "fragment", symbolizing the bringing together of distributed information into a unified dataset.

## Scope

First iteration would cover the following entity types, referred to
throughout as the **MVP entities**:

- **Parties**
- **Farms**
- **Fields**, including their metadata
- **FieldBoundaries**, including their metadata

Further entity types (points of interest, guidance/AB lines, inputs, crops, work
orders, and work records) are out of scope for this version and are expected to
be added later without breaking the mechanisms defined here. Split and merge
lineage is deferred with them (see [Split and merge](#split-and-merge)).

## What this protocol is, and is not

This protocol facilitates the *synchronization* of master data. To do so,
agrirouter maintains a canonical copy of each entity (see
[the SSOT store](#agrirouter-as-the-single-source-of-truth)). That storage exists **only** to enable synchronization. In particular,
this protocol is explicitly **not**:

- a history or archival store for master data;
- a data-maintenance user interface;
- a product marketed as a central "source of truth" for the industry.

Users continue to create and edit master data in whichever connected system they
prefer. Any participating system may disconnect and later reconnect with no loss
of synchronization capability.

## Notational conventions

Data structures in this document are illustrated using JSON [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) for
readability. Unless a section states otherwise, these illustrations are
**non-normative examples**. The normative on-the-wire encoding is defined in
[Encoding](#encoding). Geometries are expressed as Well-Known Text, and
timestamps use the date and time formats of [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339). Names inside `content`
follow [ADAPT](#relation-to-adapt) and are camelCase; all other names are
snake_case.

# Terminology

Application:
an agrirouter application as defined by the agrirouter platform: a software
  product or machine platform registered with agrirouter. It takes part in
  master-data synchronization through one or more endpoints.

Endpoint:
an agrirouter endpoint as defined by the agrirouter platform. An application may
  operate one or more endpoints, and names each by an `external_id` of its own
  choosing, unique within the tenant. Master-data opt-in is configured per
  endpoint (see [Routing and opt-in](#routing-and-opt-in)), and the endpoint is
  the scope of the identifier mapping (see [Identifier mapping](#identifier-mapping)).

Entity:
a single master-data object of one of the supported types (a party, a farm,
  a field, or a field boundary).

Canonical object:
the version of an entity held by agrirouter in the Single Source of Truth store
  (see [the SSOT store](#agrirouter-as-the-single-source-of-truth)). It carries the agrirouter-assigned identifier.
  agrirouter keeps the identifier mapping for it alongside, not in it (see
  [Identifier mapping](#identifier-mapping)).

Local identifier:
the identifier by which one endpoint knows an entity in its own store. A
  application's store is scoped to the endpoint, not to the application: a product
  that holds several organizations, or bridges to a platform that does, commonly
  holds the same record in more than one of them, under a different identifier in
  each. A local identifier is therefore unique within an endpoint.

agrirouter identifier:
the stable, globally unique identifier that agrirouter assigns to the canonical
  object. Formatted as a UUID [RFC 4122](https://www.rfc-editor.org/rfc/rfc4122).

Identifier mapping:
agrirouter's per-endpoint table from an endpoint's `(type, local_id)` to the
  `agrirouter_id` of a canonical object; *mapping* for short. It is not a
  "binding table": not every entry in it was bound (see
  [Identifier mapping](#identifier-mapping)).

Mapping entry:
one row of the identifier mapping, however it was created: by a send that
  created the canonical object, or by a bind.

Bound:
said of a local identifier or an agrirouter identifier that has a mapping entry
  for the endpoint, however that entry was created, as in the rejection reasons
  `LOCAL_ID_ALREADY_BOUND` and `AGRIROUTER_ID_ALREADY_BOUND`.

Bind:
the endpoint's explicit declaration that a canonical object is one of its
  records: `PUT /masterdata/<types>/{local_id}/id-mapping/{agrirouter_id}`, or in
  bulk in `id_mappings` on the confirmation that ends reconciliation (see
  [Identifier mapping](#identifier-mapping)). A *binding* is one such pair as
  submitted (`IdMappingBinding`). Binding creates a mapping entry; it is not a
  change to the entity.

Correct:
to replace a set of the endpoint's mapping entries as one target state, with
  `POST /masterdata/<types>/id-mapping-corrections` (see
  [Correcting a binding](#correcting-a-binding)). A correction is neither a
  re-bind nor an unbind of single pairs.

Match:
the endpoint's decision, by a person or by a rule, that a received object and a
  local record are the same entity. A match can be wrong, and a correction is
  how it is repaired; agrirouter never matches. A lookup by identifier is not a
  match: an object that arrives carrying the endpoint's `local_id`, or that the
  application resolves by `agrirouter_id` in its own correspondence table, needs
  no decision.

Reconciliation:
the initial-load phase (`RECONCILING`) in which the endpoint matches the
  canonical set against its own data, resolves conflicts, and ends by confirming
  with its bindings (see [Initial load](#initial-load)). An identity change after
  the initial load is a correction, not a reconciliation.

Source endpoint:
for a given change, the endpoint through which it was written. agrirouter
  records it on the revision the change produces, as `source_endpoint_id`.

# Architecture overview

## agrirouter as the Single Source of Truth

agrirouter holds a **Single Source of Truth (SSOT) entity store**. For every
synchronized entity it stores:

1. the *canonical version* of the entity, and
2. an *identifier mapping* that records, for each endpoint that knows the entity, that endpoint's local identifier for it.

The SSOT store is what makes robust n:m synchronization tractable: it provides a
single place against which updates are reconciled, it powers loop prevention (see
[Loop prevention](#loop-prevention)), and it lets a newly connected or returning system be seeded from a
known-good set (see [Initial load](#initial-load)).

The choice of a canonical central store — rather than a purely meshed exchange —
is a settled design decision for this protocol. The previously considered
standalone identifier-mapping mechanism is **not** a separate component; identifier
mapping is an intrinsic property of the SSOT store.

## Design principles

The protocol is designed around four principles. Conforming behaviour is derived
from them, and they SHOULD be used to resolve questions this document leaves open.

- **n:m exchange.** Any reasonable number of connected systems can exchange the same master data with each other.
- **agrirouter is the SSOT.** A canonical version of every entity plus a mapping to each endpoint's own identifier reduces drift and prevents update loops.
- **Hard validation and canonicity.** The exchange format MUST be unambiguous: every logical value has exactly one valid encoding, and non-conforming payloads are rejected rather than repaired, geometries aside, which agrirouter normalizes (see [Encoding and canonicity](#encoding-and-canonicity)).
- **Facilitation, not a product.** The canonical store exists only to enable synchronization; it is not exposed or marketed as a standalone data product.

## Operations

Synchronization is carried by the HTTP operations of the companion OpenAPI
document (`openapi.yaml`). Each entity type has its own paths; `<types>` below is
the collection of one supported entity type (`parties`, `farms`,
`fields`, `field-boundaries`):

| Operation                                          | Purpose                                                                                        |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `PUT /masterdata/<types>/{local_id}`                | Sends the entity (creation or update) as a merge patch: an attribute left out is unchanged, `null` removes one, see [Writing an entity](#writing-an-entity). An update carries the revision it was edited from, see [Concurrency control](#concurrency-control). |
| `POST /masterdata/<types>/requests`                | Actively requests an entity ("lazy loading"), see [Requesting objects](#requesting-objects-lazy-loading). |
| `POST /masterdata/<types>/{local_id}/archiving`  | Signals that the entity was archived, deleted or similar in the source system, see [Archiving](#archiving). |
| `POST /masterdata/<types>/{local_id}/unarchiving`  | Signals that the entity is no longer archived in the source system, see [Unarchiving](#unarchiving). |
| `PUT /masterdata/<types>/{local_id}/id-mapping/{agrirouter_id}` | Binds the endpoint's own identifier, see [Identifier mapping](#identifier-mapping). |
| `POST /masterdata/<types>/id-mapping-corrections` | Replaces bindings the user found wrong, see [Correcting a binding](#correcting-a-binding). |

What agrirouter sends would potentially travel on two streams, which serve different
purposes and are independent of each other:

| Stream | Scoped to | Carries |
| --- | --- | --- |
| `GET /masterdata/events` | the application | live changes: canonical objects, archived or not, for every tenant the application is routed to. One frame per recipient endpoint, named by `recipient_endpoint_id` (see [Common envelope](#common-envelope)) |
| `GET /endpoints/{external_id}/masterdata-initial-load/events` | one endpoint | the canonical set of every opted-in entity type for that endpoint's [initial load](#initial-load), ending when the response closes |

Both streams deliver every canonical object as a `MASTERDATA_CHANGED` frame: the
canonical state of that object at that revision, not a report of what just
happened to it. An archived object is a `MASTERDATA_CHANGED` frame carrying
`archived: true`, whether it was just archived, was edited while archived, or is
part of an initial load; `archived` is the only signal of an object's lifecycle
state, and a receiver applies it as described in
[Receiving an archived object](#receiving-an-archived-object).

Only `/masterdata/events` carries a position, as `Last-Event-ID` (see
[Downtime and resume](#downtime-and-resume)). An initial-load stream delivers a fixed limited set rather
than a sequence of changes and has no position at all.

The two may run concurrently and are not deduplicated, so an
object may potentially arrive on both if another endpoint changed the object while an endpoint is loading corresponding set of objects. Since applying to local store should be idempotent
and guarded by `revision` (see
[Applying what agrirouter returns](#applying-what-agrirouter-returns)).

A write operation answers with the resulting canonical object, which is the
second channel and is not merely an acknowledgement — see
[Applying what agrirouter returns](#applying-what-agrirouter-returns).

Which entity types an endpoint takes part in is settled in two steps by two
different actors: the application **declares** what its endpoint is able to
exchange, and the user **selects**, when giving that endpoint a masterdata
route, which of those it does exchange. Neither step is directional in the MVP: a
selected entity type is exchanged in both directions (see
[Routing and opt-in](#routing-and-opt-in)).

# Data model

This section defines the canonical object model for the MVP entities, fully aligned and reconciled with the outcomes of the FarmSPT project.
FarmSPT defines the content. Each object encodes it in a type based on the
corresponding [ADAPT](https://adaptstandard.org/) 2.0.2 type, so ADAPT tooling can
read it, and adds what ADAPT has no slot for
([ADR 11](./architecture/11-entity-model.md), see [Relation to ADAPT](#relation-to-adapt)).

## Common envelope

Every entity is an envelope carrying sync state, with the master data in
`content`. Example (non-normative):

~~~ json
{
  "type": "field",
  "archived": false,
  "revision": 7,
  "modified_at": "2026-07-14T09:20:00Z",
  "tenant_id": "3a4b5c6d-7e8f-9012-3456-789abcdef012",
  "source_endpoint_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210",
  "recipient_endpoint_id": "2b3c4d5e-6f70-8192-a3b4-c5d6e7f80912",
  "content": {
    "id": {
      "referenceId": "PFD-00042",
      "uniqueIds": [
        { "idText": "1f2e3d4c-5b6a-7089-90ab-cdef01234567", "idTypeCode": "UUID", "idSource": "https://agrirouter.com" },
        { "idText": "PFD-00042", "idTypeCode": "STRING", "idSource": "https://fmis.example.com" }
      ]
    },
    "name": "North 40"
  }
}
~~~

Envelope fields:

- `type` (string): the entity type; one of `party`, `farm`, `field`, `fieldBoundary`. Always present on delivery. Optional on send, where the path implies it.
- `archived` (boolean): whether the entity is currently archived. Always present on delivery, where it reflects the current SSOT state and is the only signal of the object's lifecycle state. **Required on send**: on a write that creates the canonical object it sets the initial state, and on any other write it MUST equal the object's current state (see [Lifecycle](#lifecycle)). The state of an existing object changes only through [archiving](#archiving) and [unarchiving](#unarchiving).
- `revision` (integer): a monotonically increasing counter maintained by agrirouter for the canonical object. It is central to loop prevention and conflict detection (see [Loop prevention](#loop-prevention)). It is never taken from a sent object: the revision an application edited from travels in the `x-agrirouter-base-revision` header, where it is compared and discarded (see [Concurrency control](#concurrency-control)).
- `modified_at` (string): the [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) timestamp of the last accepted change.
- `tenant_id` (string): the tenant the object belongs to ([RFC 4122](https://www.rfc-editor.org/rfc/rfc4122)). It is set by agrirouter; on send the tenant follows from the acting endpoint, and a value a sender supplies MUST be that tenant. A single application stream carries every tenant the application is routed to (see [Routing and opt-in](#routing-and-opt-in)), so on delivery this is the field that says which of them an object belongs to, and a receiver holding data for several tenants MUST partition on it rather than on the connection.
- `source_endpoint_id` (string): the endpoint whose change produced the current canonical revision. It always belongs to `tenant_id`. It is the key [origin suppression](#loop-prevention) is decided on.
- `recipient_endpoint_id` (string): the endpoint this copy is for — the endpoint whose local identifiers the object's `id` and every reference within it carry. It always belongs to `tenant_id`. The mapping is scoped to the endpoint (see [Identifier mapping](#identifier-mapping)), so a delivered object is rendered per recipient endpoint: an application with two entitled endpoints in one tenant receives the same canonical object twice, once for each. On a write response it is the acting endpoint.
- `content` (object, required): the entity's master data, its identity included.

`type`, `revision`, `modified_at`, `tenant_id`, `source_endpoint_id`, and
`recipient_endpoint_id` are assigned by agrirouter, and an application MAY send an
object back exactly as it was delivered. On send the envelope fields fall into
three groups:

- **Read-only:** `revision`, `modified_at`, `source_endpoint_id`, and
  `recipient_endpoint_id` are ignored on send, not rejected, so that a delivered
  object can be sent back as it is, also through another endpoint of the
  application.
- **Identity the request already decides:** `type` and `tenant_id` are optional.
  If sent, they MUST match the object written — the path's entity type and the
  acting endpoint's tenant — or the write is rejected with `400`.
- **Lifecycle state:** `archived` is required, because leaving it out would decide
  something: a write cannot always know whether it creates or updates, and no
  default is safe. A write without `archived` is rejected with `400`; one whose
  `archived` contradicts the object's current state with `409` (see
  [Lifecycle](#lifecycle)).

### Identity

`content.id` identifies the object. On delivery it carries up to two identifiers in
`uniqueIds`, at most one of each:

- the agrirouter entry (`idTypeCode` `UUID`, `idSource` `https://agrirouter.com`): the [agrirouter identifier](#terminology). It is assigned by agrirouter on first receipt and is absent when an endpoint creates a not-yet-known entity. It MUST NOT be chosen or changed by an application.
- the local entry: **always the local identifier of the endpoint at the near end of the transfer.** On send the sending endpoint's own identifier for the entity is its `referenceId`, which is required (see below). On delivery agrirouter replaces it with the *receiving* endpoint's own identifier, and omits it when there is none — see [Identifier mapping](#identifier-mapping). A delivered object therefore never names an identifier the receiving endpoint did not itself declare.

On delivery `referenceId` is the receiving endpoint's local identifier, and is
absent exactly when there is none. The local entry repeats it in `uniqueIds` only
where the endpoint sent one (see below). `idSourceTypeCode` is not used.

On send, agrirouter takes the local identifier from `referenceId`, and the local
entry is the entry of `uniqueIds` whose `idText` equals it. Its `idTypeCode` and
`idSource` are the endpoint's own: agrirouter keeps them with the binding and
delivers them back to that endpoint unchanged, in the object's `id` and in
references to it, as its latest write of the object sent them. When that write sent
no local entry, none is delivered: `uniqueIds` holds the agrirouter entry alone,
and `referenceId` still carries the local identifier. A binding sends no local
entry either. They are never shown to another endpoint.

On send `uniqueIds` holds at most the local entry and the agrirouter entry, the
one with `idSource` `https://agrirouter.com`, at most one of each, in any order.
A write is rejected with `400` if `uniqueIds` holds any other entry. An application holding further
identifiers for an object MUST NOT send them.

On send, `referenceId` MUST equal the `{local_id}` in the path, and an agrirouter
entry, if sent, MUST be the object that `local_id` is bound to, or the write is
rejected with `400`. This document writes `local_id` and `agrirouter_id` for the
two identifiers, as the paths and the binding operations name them.

### References

A **reference** to another entity (for example a field referring to its farm) is
a property `_agmasync_<name>Ref`, or `<name>Ref` inside a prefixed value
(`parentOrganizationRef` in `_agmasync_details`). Its `id` identifies the target as
`content.id` does: by the target's agrirouter identifier, the referencing
endpoint's local identifier for the target, or both:

~~~ json
"_agmasync_farmRef": {
  "id": {
    "referenceId": "FRM-7",
    "uniqueIds": [
      { "idText": "7c1d2e3f-4a5b-6c7d-8e9f-001122338899", "idTypeCode": "UUID", "idSource": "https://agrirouter.com" },
      { "idText": "FRM-7", "idTypeCode": "STRING", "idSource": "https://fmis.example.com" }
    ]
  }
}
~~~

The local identifier in a reference is the *referencing* endpoint's identifier
for the target, not the target's canonical one. The two identifiers are therefore
not interchangeable in both directions:

- **On send**, an application MAY use either. A reference without an agrirouter entry
  is resolved by its `referenceId` against the acting endpoint's own
  [identifier mapping](#identifier-mapping). If it does not resolve — the target
  has not been sent or bound by that endpoint yet — the request MUST be rejected,
  and the application MUST send or bind the target through the same endpoint
  before the object referencing it. A target is always in the referencing object's tenant: an agrirouter identifier
  naming an object of another tenant does not resolve either. A reference with
  neither an agrirouter entry nor a `referenceId` names no target, and the request
  MUST be rejected with `400`.
  An application may also hold an object whose target it does not hold, the
  reference having been delivered without a local identifier (see
  [Identifier mapping](#identifier-mapping)). It cannot name that target in either
  identifier, and where the slot is a required attribute — a boundary's `_agmasync_fieldRef` — it has
  no valid write at all. It MUST
  [request](#requesting-objects-lazy-loading) the target, create it locally, and
  bind the identifier it issues, before writing the object that references it.
- **On delivery**, agrirouter MUST include the agrirouter entry, and MUST replace the
  local identifier with the receiving endpoint's own identifier for the target, omitting
  `referenceId` and the local entry when there is none. It MUST NOT be left as the sender's: a receiving endpoint
  resolves the target through its agrirouter identifier, so the sender's local identifier carries no
  meaning in the receiver's namespace, and passing it through would disclose the
  sender's internal key for the target. This is the same rule the object's own
  `id` follows (see [Identity](#identity)), and it is why a delivered object is
  rendered per recipient endpoint rather than once per object: every reference in
  it is resolved in that endpoint's namespace.

This keeps the agrirouter identifier off the write path: an application builds references from
its own identifiers, and does not have to capture and correlate canonical ids before
it can send the objects that reference them. Ordering still applies — a target must
be sent before the first reference to it.

### Weak references

A **weak reference** is a reference outside the dependency order, typed
`WeakRef` rather than `Ref`. A field's `_agmasync_activeBoundaryRef` is one: the
boundary references its field, so a reference back from the field cannot be
ordered. On send it is a reference like any other: it resolves as described
above, and its target must have been sent or bound first. It differs on
delivery only:

- **Its target may arrive after the object referencing it.** agrirouter delivers
  in the order of the other references, so on initial load and catch-up a field
  arrives before its boundaries. A receiver MUST apply the referencing object
  without waiting for its target, and links the target when it arrives. The
  target is in the set, since it existed when the reference was written.
- **It is not part of opt-in.** It adds nothing to the dependency closure. An
  endpoint that does not select the target's entity type ignores the reference,
  as for any reference (see [Entity dependencies](#entity-dependencies)).
- **Its target may no longer meet the attribute's rule.** Moving or archiving
  the target does not change the reference. The attribute says how a receiver
  treats that.

A field and a new active boundary therefore take three writes: the field, the
boundary, and the field again, naming the boundary. Switching to a boundary that
exists is one write of the field.

## Party

A **party** is a legal or natural actor: a *person*, an *organization*, or one whose
party type its sender does not record. Based on the ADAPT `Party`.

Canonical attributes:

- `name` (string, required): the name the party is known by — an organization's name, a person's full name.
- `description` (string, optional): free text about the party.
- `_agmasync_details` (object, optional): whether the party is a person or an organization, with the attributes specific to that party type (see [Party details](#party-details)).
- `contactInfo` (object, optional): the ADAPT contact block.
  - `addressContactMethods` (array): addresses, each with an `addressContactTypeCode` from the ADAPT AddressContactType list, plus `BILLING`, which this document adds. The party's address is the `PHYSICAL` entry, its billing address the `BILLING` entry. An address carries `addressLines` (street, PO box, one entry per line), `city`, `postalCode`, `countrySubdivision`, `country`, and `countryCode` (ISO 3166-1 alpha-2).
  - `telecommunicationContactMethods` (array): `valueText` with a `telecommunicationContactTypeCode` from the ADAPT TelecommunicationContactType list: phone `FIXED_PHONE`, mobile `MOBILE_PHONE`, `FAX`, email `EMAIL`.

  Each list holds at most one entry per type code.
- `_agmasync_taxNumber` (string, optional): identifier assigned by tax authorities.
- `_agmasync_taxId` (string, optional): numerical identifier assigned by tax authorities.
- `_agmasync_tradeId` (string, optional): numerical identifier assigned by public authorities.

### Party details

`_agmasync_details` is discriminated by its `partyTypeCode`, a closed set. The
party itself carries no `partyTypeCode`, as it would in ADAPT.

- `PERSON`: a natural person.
  - `title` (string, optional).
  - `firstName` (string, optional).
  - `lastName` (string, optional).
  - `parentOrganizationRef` (reference, optional): the organization this person belongs to, such as its employer: a party whose `_agmasync_details` is an `ORGANIZATION`.
- `ORGANIZATION`: a legal entity to which persons may belong.
  - `commercialRegistryNumber` (string, optional): unique identifier out of the commercial register.

A party without `_agmasync_details` is of unknown party type. Many systems keep a customer
or grower without recording whether it is a person or a business.

A customer, or client, SHOULD be written as a party, with its farm as in
[Field](#field). A system that writes customers as farms appears to every other
system as one with farms and fields only: party data does not reach it, and a
party with several farms becomes several customers.

An application whose data model has no place for a party of unknown party type may
file it under a party type of its own choosing, or let its user decide. Whatever
`_agmasync_details` it then writes is stated to every application: the canonical party takes
that party type, and the others receive it like any other change. An application
that leaves `_agmasync_details` out of its writes keeps what is canonical (see
[Writing an entity](#writing-an-entity)).

A person's `parentOrganizationRef` is state on the person. Only a person carries one,
and it names an organization, which carries none, so the party graph is at most
two levels deep and has no cycles. agrirouter MUST reject with `400` a
`parentOrganizationRef` naming a party whose `_agmasync_details` is not an
`ORGANIZATION`, and a change or removal of party type on an organization that
persons still name.

## Farm

A grouping of fields that the farmer considers part of the same management group.
Based on the ADAPT `Farm`.

Canonical attributes (subset):

- `name` (string, required).
- `description` (string, optional): free text about the farm.
- `_agmasync_growerRef` (reference, optional): the party that holds the farm. It names a party, where ADAPT names a Grower (there is no dedicated Grower entity in AgmaSync). Absent where the farm's system does not record parties.
- `_agmasync_address` (object, optional): an address as for a party, its `addressContactTypeCode` included, replaced whole on write.
- `_agmasync_geoReference` (WKT `POINT`, optional): longitude and latitude of the farm.
- `_agmasync_specialisedUsageType` (string, optional): production orientation of the farm, such as arable farming, dairy, vineyard, or orchard. Free-form. Applications SHOULD draw values from [AGROVOC](https://agrovoc.fao.org/) where a matching concept exists.

## Field

A named physical space where production agriculture takes place, used to partition and identify data.
Based on the ADAPT `Field`.

Canonical attributes (subset):

- `name` (string, required).
- `description` (string, optional): free text about the field.
- `arableArea` (object, optional): nominal area, `numericValue` with `unitOfMeasureCode` `ha`.
- `_agmasync_farmRef` (reference, optional): the farm this field belongs to. The field's grower is its farm's `_agmasync_growerRef`.
- `_agmasync_activeBoundaryRef` ([weak reference](#weak-references), optional): the field's active boundary, one per field. A receiver treats an archived boundary, or one whose `_agmasync_fieldRef` names another field, as no active boundary. An application that moves or archives a field's active boundary SHOULD also write the field, naming another boundary or `null`.
- `timeZone` (string, optional): the field's time zone, an IANA identifier such as `Europe/Berlin`.
- `_agmasync_soil` (object, optional):
  - `type` (Enum value like: `SAND`, `LOAMY_SAND`, `HEAVY_LOAMY_SAND`, `SANDY_TO_SILTY_LOAM`, `CLAYEY_LOAM`, `CLAY`),
  - `ratingPoints` (integer 0–100, optional): soil rating points (Bodenzahl / Ackerzahl). Germany only, as defined by the [Bodenschätzungsgesetz](https://www.bundesfinanzministerium.de/Content/DE/Standardartikel/Themen/Steuern/Weitere_Steuerthemen/2014-07-21-bodenschaetzung-anlage-VRBodSchaetzG.pdf?__blob=publicationFile&v=1).
- `_agmasync_topography` (number, optional): slope, gradient like 7°
  - 👷‍♂️ _to be refined_
- `_agmasync_harvestPeriod` (object, optional): see [Harvest period](#harvest-period).
- `_agmasync_metadata` (object, optional): additional key/value metadata that does not fit a defined attribute. An application leaves the keys it does not understand out of its writes, which keeps them (see [Writing an entity](#writing-an-entity)).

A field has one parent, its farm, as in ADAPT. A field held by another party
than its farm's grower cannot be expressed.

A system that records a field's party but no farm for it MUST write one farm
per party itself. The system:

- writes the farm when it first sends a field of that party;
- sets the farm's `name` to the party's name when it creates the farm, and does not change it when the party is renamed later;
- sends only `name` and `_agmasync_growerRef`, naming the party;
- gives the farm a stable local identifier of its own, never the same as the party, and uses it for every later field of that party.

It is an ordinary farm: nothing marks it as virtual, and other systems may
maintain it. A system that shows no farms MUST keep a received field's
`_agmasync_farmRef` by leaving it out of its writes.

## FieldBoundary

A geometry that identifies the geo-spatial coordinates of a field.
The boundary can be used to define the area for a particular operation, a particular crop or crops, or for legal purposes.
A field can have different boundaries that may vary in geometry based on their specific use.
A field boundary includes the outer boundary of the editable area and the areas within the field that are left out (such as biotopes or wet patches), as holes in its geometry.
Based on the ADAPT `FieldBoundary`.

Canonical attributes:

- `_agmasync_fieldRef` (reference, required): the [field](#field) this boundary describes.
- `name` (string, optional): the name the boundary is known by.
- `description` (string, optional): free text about the boundary.
- `boundary` (object, required):
  - `geometry` (WKT, required): the field boundary, accepted as a `POLYGON` or `MULTIPOLYGON` and delivered as a `MULTIPOLYGON`. An area left out is a hole: a further ring of the polygon whose exterior encloses it (see [Encoding](#encoding)).
  - `boundaryCreationMethodCode` (string, optional): from the [ADAPT BoundaryCreationMethod](https://adaptstandard.org/dtd.html) list. Enum value like:

    - `UNKNOWN`:	Creation method is unknown
    - `MANUAL`: Hand drawn in a computer system (FMIS) based on imagery or other information.
    - `DRIVEN`: Record a series of points that define the boundary by driving a machine (e.g. tractor) equipped with a GNSS receiver around the perimeter of the field.
    - `SURVEYED`: Defined by a professional surveyor
    - `AUTO_OPERATION`: Automatically generated in a software tool based on an as-applied/coverage map from a field operation
    - `AUTO_IMAGERY`: Automatically generated in a software tool based imagery
    - `ADMINISTRATIVE`:	Boundary is provided by some third party authority (generally governmental) and actual creation method is unknown
  - `gNSSBaseStationTypeCode`, `gNSSBaseSurveyTypeCode` (string, optional): from the ADAPT GNSSBaseStationType and GNSSBaseSurveyType lists.
  - `gNSSCorrectionNetworkName`, `gNSSCorrectionNetworkBrand` (string, optional): the GNSS correction network the geometry was recorded with, and its provider.
  - `gNSSDataQualityMetrics` (array, optional): metrics documenting the quality of the GNSS data the geometry was recorded with, as in ADAPT. Each entry has a `definitionCode` from the ADAPT Data Type Definitions of the `GNSS_DATA_QUALITY_METRICS` scope and a `valueText`, read as that definition says. For example, `MinimumGNSSQualityIndicatorCode` with `4` states RTK fixed.

  Everything in `boundary` other than `geometry` describes how the geometry was recorded, so a new geometry replaces it (see [Writing an entity](#writing-an-entity)).
- `_agmasync_boundaryType` (string): the boundary classification. Enum value like:

  - `CONCEPTUAL`: Used to define fields at the highest level, e.g. for communication with service providers.
  - `OPERATIONAL`: Used to define management areas for specific fieldwork.
  - `ECONOMIC_DEFINED`: Used for planning and analysis for economic purposes, e.g. for sustainability programmes or invoicing.
  - `ADMINISTRATIVE_RECEIVED`: Used for data organisation see [AgGateway](https://aggateway.org/Portals/1010/WebSite/About%20Us/FIELD%20BOUNDARY%20FLYER%20122123.pdf?ver=2024-01-03-212959-590)
- `_agmasync_harvestPeriod` (object): see [Harvest period](#harvest-period). If the boundary's field also defines a harvest period, the boundary's period MUST fall within it: `validFrom` no earlier than the field's `validFrom`, and `validTo` no later than the field's `validTo` (an absent field `validTo` imposes no upper bound).
- `_agmasync_regulatoryRequirements` (string, optional): Enum value like:

  - `RED_ZONE_NITROGEN`: Red zone identification (N,P overfertilization)
  - `WATER_PROTECTION_AREA`: Including a water protection area
- `_agmasync_metadata` (object, optional): additional key/value metadata that does not fit a defined attribute. An application leaves the keys it does not understand out of its writes, which keeps them (see [Writing an entity](#writing-an-entity)).

A boundary's `archived` state ([Archiving](#archiving)) and its field's [`_agmasync_activeBoundaryRef`](#field) are independent: a field may have any number of boundaries that are not archived, one for each use, and a system that flags one boundary per field as active maps that flag to `_agmasync_activeBoundaryRef`, not to `archived`.

### Entity dependencies

A field boundary references the field it describes; a field MAY reference a farm;
a farm MAY reference the party that is its grower; and a person MAY reference the
organization it belongs to. A field MAY also name its active boundary, by a
[weak reference](#weak-references): it is outside the dependency order and does
not constrain opt-in.

A person's `parentOrganizationRef` references a party from a party, so dependency order is
per object rather than per entity type: a person with a `parentOrganizationRef` follows the
organization it names, on send and on delivery.

Only a boundary's `_agmasync_fieldRef` is a **required** reference. The others
are **optional**, so a system may model farms and fields without parties, or
fields alone. Parties and fields are linked only through a farm, so an endpoint
with both also takes farms. These two constrain what an endpoint declares and
selects (see [Routing and opt-in](#routing-and-opt-in)). An endpoint may receive a
reference whose target's entity type is not selected on it. It:

- MUST ignore that reference, and cannot [request](#requesting-objects-lazy-loading) its target;
- MUST leave the attribute out of its writes, which keeps it for the applications that model it. A `null` there would remove it for all of them (see [Writing an entity](#writing-an-entity)).

## Harvest period

Many systems attach fields (and other entities) to a *harvest year*: when a new
harvest year begins, the entity transitions into it while the previous year's data
is retained, and copies of attributes such as boundaries may be created for the new
year. Two conflicting conventions exist in the field: a discrete `year: NNNN`, and
a `valid-from` / `valid-to` interval. Complicating matters, a "harvest year" is not
always a calendar year — depending on region, crop, and climate it may span a few
months or several calendar years.

To keep the canonical form unambiguous, `_agmasync_harvestPeriod` is defined as an interval:

- `validFrom` (string, required): the start date ([RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) full-date).
- `validTo` (string, optional): the end date; absent means "open / current".
- `label` (string, optional): a human-facing designation such as `"2026"` or `"2025/2026"` for systems that present a discrete year.

An application that natively uses a discrete year MUST map it to an interval on send
and MAY use `label` to round-trip its own presentation.

## Relation to ADAPT

`content` follows the ADAPT 2.0.2 type it is based on, with these deviations:

| Deviation | Why |
| --- | --- |
| A property ADAPT has no slot for is named `_agmasync_` plus the AgmaSync name in camelCase, and has the AgmaSync type. No ADAPT property starts with `_`. | FarmSPT content ADAPT lacks stays typed and validated, rather than becoming context items. |
| ADAPT's reference strings (`growerId`, `farmId`, `fieldId`, `activeBoundaryId`) are not used. References are `_agmasync_<name>Ref` objects carrying an `Id`, and a farm's `_agmasync_growerRef` names a party. | A reference says which identifier it holds, and Grower is not an entity. |
| `referenceId` is optional, and a delivered `uniqueIds` holds only the agrirouter entry and, where the receiver sent one, its local entry. A sent one holds no others. | An object or target the receiver has not bound has no local identifier for it. [Hard validation](#hard-validation): an entry agrirouter would not keep is rejected, not dropped. |
| The party carries no `partyTypeCode`. `_agmasync_details.partyTypeCode` carries the party type, as `PERSON` or `ORGANIZATION`. | A party of unknown type is one without details, and absence keeps another application's statement under merge patch. |
| A person's parent is `_agmasync_details.parentOrganizationRef`, which names an organization. ADAPT's `parentPartyId` sits on any party. | The party graph stays two levels deep and free of cycles: a person belongs to an organization. |
| FieldBoundary `name` is optional. | Not every system names boundaries. |
| agrirouter delivers WKT in one canonical form, and `arableArea` is in `ha` only (see [Encoding](#encoding)). | [Hard validation](#hard-validation). |

A FarmSPT attribute that a later ADAPT version gives a slot keeps its prefixed
name until a breaking version of this document moves it.
[examples](./examples/) shows one farm in this encoding.

# Encoding and canonicity

## Encoding

The normative wire encoding is JSON as defined by the schemas of `openapi.yaml`,
whose `content` types are based on ADAPT 2.0.2 (see
[Relation to ADAPT](#relation-to-adapt)).

Geometries are Well-Known Text in WGS84 (EPSG:4326), as in ADAPT. Positions are
`longitude latitude` or `longitude latitude altitude`.

A polygon's first ring is its exterior and every further ring a hole, whichever
direction each runs in. An area inside the boundary that is not part of the
field, such as a pond or a biotope, is a hole of the polygon whose exterior
encloses it, never a polygon of its own. An area inside a hole that belongs to
the field again is another polygon of a `MULTIPOLYGON`. Points and lines, such as
poles and fences, are not carried ([ADR 17](./architecture/17-holes-not-obstacles.md)).

agrirouter accepts any valid WKT within these limits, and rejects the rest:

- Only `POINT`, `POLYGON`, and `MULTIPOLYGON`, each where its attribute allows it.
- No `EMPTY`, no `M` coordinates, and one dimension for every position.
- The decimal point is a period. The WKT grammar's comma is ambiguous with the comma between positions.
- A `POLYGON` or `MULTIPOLYGON` is valid as in [OGC Simple Features](https://portal.ogc.org/files/?artifact_id=25355) (06-103r4 6.1.11), checked in longitude and latitude ([ADR 18](./architecture/18-valid-polygons.md)):
  - every ring is closed and simple;
  - rings touch at points only, and neither cross nor share a segment;
  - every hole lies inside the exterior, and no hole inside another;
  - the interior is connected;
  - the polygons of a `MULTIPOLYGON` do not overlap, and touch at points only.

agrirouter stores and delivers every geometry in one canonical form, so two
encodings of one geometry are one value:

- The geometry type in upper case, one space, and, for positions with altitude, `Z` and one space.
- Coordinates are separated by one space, positions by a comma and one space, and parentheses carry no whitespace inside them.
- A number is the IEEE 754 double the input denotes, in the shortest decimal that reads back as it: no exponent, no leading or trailing zeros, and `0` rather than `-0`.
- A `POLYGON` is the `MULTIPOLYGON` of that one polygon, so every area is delivered as a `MULTIPOLYGON`.
- A position that repeats the one before it is dropped.
- A polygon's first ring runs counter-clockwise and every further ring clockwise, as in [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946).
- Every ring starts at its northmost position, then eastmost.
- A polygon's holes follow its exterior ordered by their first position, northmost first, then eastmost, with the next positions breaking a tie. The polygons of a `MULTIPOLYGON` are ordered the same way by their exterior rings.

`POLYGON((9.56 52.205,9.566 52.205,9.5665 52.208,9.56 52.205))` is delivered as
`MULTIPOLYGON (((9.5665 52.208, 9.56 52.205, 9.566 52.205, 9.5665 52.208)))`.

Areas are in hectares: `unitOfMeasureCode` is `ha`.

## Hard validation

Regardless of the finalized encoding, the following rules are normative:

- The format MUST be **canonical**: every logical value has exactly one valid encoding. Producers MUST emit the canonical form; there is no "tolerant" reading of equivalent-but-different encodings. Geometries are the exception: agrirouter reads any valid WKT and normalizes it (see [Encoding](#encoding)), because WKT tools do not share one spelling and ADAPT and ISOXML give ring direction no meaning.
- `null` is not a value. In a write it is the instruction to remove an attribute (see [Writing an entity](#writing-an-entity)); a canonical object never contains it.
- agrirouter MUST validate every incoming master-data payload against the defined subset. If validation fails, the request MUST be **rejected with an error** and MUST NOT be applied to the SSOT or forwarded. Payloads are not silently repaired, beyond normalizing geometries.
- Validation and rejection apply only to the operations defined here; they do not change the handling of other, pre-existing agrirouter traffic.

## Extensible enumerations

Agricultural vocabularies grow: a new boundary creation method or a new regulatory
zone appears long after an implementation has shipped. A JSON Schema `enum` is by
definition a closed set, so every such addition would be an incompatible change
requiring alignment with every deployed application.

This protocol therefore adopts the Zalando RESTful API Guidelines convention for
open-ended value lists ([rule 112](https://opensource.zalando.com/restful-api-guidelines/#112)).
Where a value set is not fully under this protocol's control, or cannot be
considered complete for any imaginable future feature, the attribute is typed as a
plain string, the currently known values are given as `examples`, and its
description in [openapi.yaml](./openapi.yaml) is prefixed with `[Extensible enum](https://github.com/DKE-Data/masterdata-sync-working-group/blob/main/specification.md#extensible-enumerations)`.
`enum` is reserved for sets this protocol itself fixes and considers complete.

The values listed for an extensible enum are those known at the time of writing,
not an exhaustive set. Normatively:

- A value outside the listed set MUST NOT be a validation failure (see [Hard validation](#hard-validation)) and MUST NOT cause the entity to be rejected, dropped, or altered.
- Receivers MUST tolerate unknown values: never rewrite one, and where the value drives behaviour, fall back to the handling they apply to an unknown value. A receiver that cannot store an unknown value leaves the attribute out of its writes, which keeps it (see [Writing an entity](#writing-an-entity)).
- Values are `UPPER_SNAKE_CASE`.
- Where an [ADAPT](https://adaptstandard.org/dtd.html) enumeration covers the same concept, the values are that enumeration's codes, unchanged, and a value ADAPT adds is a value of the attribute. Today these are `boundaryCreationMethodCode`, `addressContactTypeCode` (ADAPT `AddressContactType` plus `BILLING`), `telecommunicationContactTypeCode` and `idTypeCode`.
- Adding a value is a compatible change and MAY happen in a minor revision of this document. Removing or renaming a value is breaking and MUST NOT.

## Identifier mapping

agrirouter maintains, per canonical object, a mapping between its `agrirouter_id`
and each endpoint's `local_id` for that object. The mapping is keyed by the
**endpoint**: a `local_id` names a record only in the namespace of the endpoint
that sent it (see [Terminology](#terminology)). The endpoint is the acting one,
named in `x-agrirouter-endpoint-id`. Every canonical object belongs to the tenant of the endpoint that created it.

Within a tenant, agrirouter delivers a change to each of the application's
entitled endpoints, each in its own namespace. A record held in several tenants
is a different canonical object in each, and is sent into each of them by the
application, not by agrirouter: a change it applies from one tenant reaches
another only if the application sends it there. Whether it does is the
application's decision about its own data.

- On receiving an entity sent under `local_id` X by endpoint E:

  - if the mapping already resolves (E, X) to a canonical object, that object is updated;
  - otherwise a new canonical object is created in E's tenant, `agrirouter_id` is assigned, and (E, X) is recorded in its mapping.
- When agrirouter delivers a canonical object to endpoint E, it MUST set the local identifier in `content.id` to E's own identifier for the object when the mapping holds one, so the receiver can reconcile against its local data without a lookup, and MUST omit it when it holds none (see [Identity](#identity)). An absent local identifier is meaningful: it states that agrirouter does not believe E holds this object, which is what makes an unbound object recognisable as one E must create locally (see [Disconnection and re-connection](#disconnection-and-re-connection)).
- **The mapping is delivered one endpoint at a time, and only to that endpoint.** agrirouter holds every endpoint's `local_id` for a canonical object, but a delivered copy carries at most the recipient's own, named by `recipient_endpoint_id` (see [Common envelope](#common-envelope)). This holds between endpoints of one application as much as between applications: an endpoint learns what *it* calls an object, never what a sibling calls it. agrirouter MUST NOT disclose one endpoint's local identifiers to another: nothing in synchronization consumes them — a receiver resolves through `agrirouter_id` — and they are an application's internal keys for a user's data. See [Security considerations](#security-considerations).
- The mapping MUST remain compatible with the ISOXML **LinkList** concept (ISO 11783-10, Annex E), so that identifier correspondence can be expressed to task-data-based tooling.

A mapping also comes into existence the other way round, when an endpoint
recognises a delivered canonical object as one it already holds. The endpoint
MUST declare that by **binding** its own identifier to the object; agrirouter
never infers a mapping from the content of an object. Binding is not a change to
the entity: it creates no revision, does not alter `source_endpoint_id`, and is
delivered to nobody. Until it has bound, an endpoint MUST NOT send that object,
because the send does not resolve and creates a second canonical object for the
same entity. During
[initial load](#initial-load) the bindings for a whole set are
carried on the confirmation that ends reconciliation. The concrete operations are
described in `openapi.yaml`.

Each endpoint binds for itself, including where an application keeps one physical
record behind several of them. Such an application holds one binding per
(endpoint, object) pair, and the `local_id` it binds may be the same string for
each. Binding is what makes the second endpoint's copy sendable at all: without
it that endpoint's send does not resolve and creates a duplicate canonical object,
however well the first endpoint is bound. A delivery that carries no local
identifier is the prompt: an endpoint that recognises the object in a store it
shares with a sibling binds and creates nothing. Waiting for that prompt leaves a
window in which the sibling's own send of the record duplicates it, so a
application that keeps one store behind several endpoints SHOULD bind the record
on its other entitled endpoints as soon as it learns the `agrirouter_id` — from
the response to the write that created it — rather than wait for each sibling's
delivery.

An endpoint's `local_id` for an object outlives its local record. An application
whose own keys change — a record re-created on edit, local duplicates merged, a
store migrated — keeps the `local_id` in its correspondence table and goes on
using it: `local_id` need not be a primary key. A record its user deleted is
[archived](#archiving). An application that drops an object from its own
store without archiving it keeps the pair as a tombstone: the object is still
delivered under that `local_id`, and the application may ignore it or recreate
it under the same identifier. No operation detaches an endpoint from an object
the network keeps — opt-in is the only filter on what it receives (see
[Security considerations](#security-considerations)).

Every operation above is keyed by an identifier the endpoint is assumed to hold:
a correction names pairs, [requesting](#requesting-objects-lazy-loading) names an
`agrirouter_id`, and an ordinary send resolves through a `local_id` already mapped.
An endpoint whose own store was restored from a backup or migrated may hold none
of them, and agrirouter does not disclose the mapping on demand — an application's
correspondence table is its own to keep. An application is expected to hold that
table durably and to restore it with the rest of its store.

A mapping otherwise outlives the connection that created it: it belongs to the
endpoint, and is not discarded when an entity type is opted out or when the
endpoint's masterdata route is removed. It does not outlive the endpoint itself:
removing the endpoint discards its mapping, and a [masterdata
reset](#masterdata-reset) discards every mapping in the tenant (see
[Disconnection and re-connection](#disconnection-and-re-connection)). agrirouter
MUST discard it together with the endpoint, so that an endpoint onboarded later
under the same `external_id` starts with an empty mapping and never inherits
bindings it did not declare.

An application SHOULD retain its correspondence table for an endpoint it removes,
under the endpoint's `external_id`. When it onboards an endpoint under the same
`external_id` again, the canonical set arrives carrying no local identifiers. A
application that kept its table resolves each object it still holds by
`agrirouter_id` and confirms the bindings in bulk, so the re-onboarding reconciles
without its user; only what diverged while the endpoint was absent can need one.
An application that kept no table reconciles by content, as on a first load.

An endpoint MUST NOT reuse one of its local identifiers for two distinct
canonical objects. If an endpoint sends a `local_id`
that is already mapped to a *different* canonical object than the one implied by
the request, agrirouter MUST reject it (see
[Asymmetric and non-unique mappings](#asymmetric-and-non-unique-mappings)). The
rule stops at the endpoint: two endpoints of one application using the same
`local_id` for unrelated entities is not a collision and MUST NOT be rejected.

### Correcting a binding

A binding is a claim, and its user can make a wrong one — most often two similar
objects matched crosswise, which no check at bind time sees, each half being a
valid binding. The endpoint corrects it with
`POST /masterdata/<types>/id-mapping-corrections`, listing the correct pair for
each `local_id` involved:

~~~ json
{ "id_mappings": [
    { "local_id": "north-local", "agrirouter_id": "north-canonical" },
    { "local_id": "south-local", "agrirouter_id": "south-canonical" } ] }
~~~

- Each listed `local_id` ends mapped to the given object, or to none where
  `agrirouter_id` is `null`.
- An object bound to a `local_id` the request does not list is not taken from it:
  the request is rejected with `409` naming that pair, so a correction is never
  half a swap. E.g. with the two bound crosswise (`north-local`↔`south-canonical`,
  `south-local`↔`north-canonical`), a request listing only
  `north-local`→`north-canonical` is rejected naming
  `south-local`↔`north-canonical`.
- Like a binding it creates no revision, does not alter `source_endpoint_id`, and
  is delivered to nobody. Repeating it changes nothing.

A correction repairs identity, not content. Revisions written through the wrong
binding stand and were delivered. The application repairs them by writing its
user's content to the now-correct objects, and its own records from the objects
it [requests](#requesting-objects-lazy-loading). An application SHOULD offer
correction where its user matches, so a mistake is undone before anything is
written through it.

A correction is for a binding the user found wrong. An application MUST NOT use it
to declare that it deleted or discarded a record (see
[Identifier mapping](#identifier-mapping)).

# Synchronization processes

## Routing and opt-in

The agrirouter default-routing model — automatically routing from "left-side"
(machine) endpoints to all "right-side" (software) endpoints — is **not**
appropriate for master data, for two reasons: master-data exchange frequently
happens between two software endpoints, and inadvertently attaching an endpoint to
a master-data network can have a large blast radius.

Therefore:

- Master-data routes MUST NOT be created by the machine→software default-route logic. An application takes part in master-data exchange only through explicit **opt-in**.
- Opt-in is expressed **per endpoint and per entity type**. An endpoint may, for example, be enabled to exchange parties and farms but not fields.
- Opt-in does **not** carry a direction in the MVP: an opted-in entity type is read/write. Directional ("read only") opt-in is a possible later addition.

What an endpoint exchanges is settled in **two steps, performed by two different
actors at two different times**:

1. the application **declares** which entity types the endpoint is able to exchange (see [Declaration: what an endpoint can exchange](#declaration-what-an-endpoint-can-exchange));
2. the user **selects**, when creating a masterdata route for that endpoint, which of the declared types it actually exchanges (see [Selection: what an endpoint does exchange](#selection-what-an-endpoint-does-exchange)). An application learns that the selection has changed from the notification of [Learning what an endpoint exchanges](#learning-what-an-endpoint-exchanges).

### Declaration: what an endpoint can exchange

An application declares, per endpoint, the entity types that endpoint is able to
exchange. The declaration describes the application's software rather than
anyone's intent: it says the endpoint can parse, store, and produce fields, not
that any user wants it to.

- The declaration is written by the application on the endpoint's master-data configuration.
- It MUST be **dependency-closed** (see [Entity dependencies](#entity-dependencies)): declaring field boundaries requires declaring fields, and declaring parties and fields requires declaring farms.

  ~~~
  field boundaries → fields
  parties + fields → farms
  ~~~

  An endpoint that could receive boundaries but not the fields they describe could not resolve them. An endpoint with parties and fields but no farms could not link the two. agrirouter MUST reject either declaration with `400`, naming the missing entity type, rather than record it or add the type. Any other combination of entity types is valid.
- Declaring an entity type enables no exchange, creates no route, and starts no [initial load](#initial-load). It only puts the type in front of the user as something selectable. Adding one to the declaration of an endpoint that already takes part therefore changes nothing until the user selects it.
- Withdrawing an entity type from the declaration narrows any selection naming it. agrirouter MUST narrow the selection to what is still declared.
- The declaration MUST stay within the entity types certified on the endpoint's software version. agrirouter MUST reject a declaration naming any other entity type with `400`, naming those types. When the endpoint's software version no longer covers a declared entity type, agrirouter MUST narrow the declaration to what the version still covers; the withdrawal rule above then applies.
- An endpoint that has declared nothing offers the user nothing to select and cannot take part in masterdata exchange

### Selection: what an endpoint does exchange

The user selects, on the endpoint's masterdata route, which of the
declared entity types the endpoint exchanges. 

- The selection MUST be a subset of the declaration.
- The selection is made by the user in agrirouter.
- An application is notified about it (see [Learning what an endpoint exchanges](#learning-what-an-endpoint-exchanges)).
- It MUST likewise be **dependency-closed**, and agrirouter MUST surface the dependency where the user makes the choice. agrirouter MUST refuse a selection that is not, naming the missing entity type, rather than add the type.
- Selecting an entity type on an endpoint that is already connected to masterdata restarts that endpoint's [initial load](#initial-load), since it is per endpoint and not per entity type, triggering the whole set to be sent again.
- Deselecting an entity type removes it from the selection and stops its delivery. The endpoint's initial-load state is left as it is, and is discarded only with the last entity type.
- **Every move of the selection is announced**, narrowings included, on the notification of [Learning what an endpoint exchanges](#learning-what-an-endpoint-exchanges).

### Learning what an endpoint exchanges

agrirouter notifies the application on its
`/masterdata/events` stream, with an `ROUTE_CHANGED` event, about the fact
that the user has changed the selection of routed entity types for an endpoint.

The event states **which entity types are selected on one endpoint**. 
It is a statement of the selection and not of a transition, which is why one event covers every way the selection changes:


Example event (non-normative):

~~~ json
{
  "event_type": "ROUTE_CHANGED",
  "tenant_id": "3c1b5a2e-7d4f-4e8a-9b6c-1f2e3d4c5b6a",
  "endpoint_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210",
  "external_id": "urn:my-app:endpoint:42",
  "entity_types": [
    { "entity_type": "party" },
    { "entity_type": "farm" }
  ],
  "changed_at": "2026-07-14T09:20:00Z"
}
~~~

Note:
- Catch-up restates the selection of every endpoint that has changed, and of every endpoint whose selection was emptied. agrirouter MUST issue `ROUTE_CHANGED` during catch-up for both. The second half is what makes a **withdrawal survive a disconnection**: an emptied endpoint has no selection to restate, so on the first rule alone it would simply never be heard from again, and an application that was offline when its user withdrew would go on believing it was opted in. agrirouter therefore retains, per endpoint, that it took part at some point.
- The event may be delivered more than once for one change and MUST be handled idempotently.
- A [masterdata reset](#masterdata-reset) empties deletes every route in the tenant.

## Initial load

A newly connected system usually **already holds its own master data**. Initial
load reconciles that existing data with the SSOT. Each endpoint has one initial-load
state, held by agrirouter on the initial-load resource and read there by the
endpoint. It covers every entity type the endpoint is opted into; there is no
state, and no stream, per entity type. The defined progression is:

1. **`LOADING_FROM_AGRIROUTER`.** Entered when the user selects master data for the endpoint, or selects a further entity type (see [Selection](#selection-what-an-endpoint-does-exchange)), and by no other means. Every one of those is a user's instruction, carried out by agrirouter; an application adding an entity type to its [declaration](#declaration-what-an-endpoint-can-exchange) does not enter it. An application MUST NOT set this state, and an attempt to do so is rejected as an out-of-order transition. The application is pointed at the endpoint by [`ROUTE_CHANGED`](#learning-what-an-endpoint-exchanges), reads the selection to see that it grew, and reads this state to find the set waiting. The endpoint collects the set by connecting to its initial-load stream, `GET /endpoints/{external_id}/masterdata-initial-load/events`, over which agrirouter sends every canonical object of every opted-in entity type it is entitled to receive. The set may include objects that are [archived](#archiving): see [Archived objects are part of the set](#archived-objects-are-part-of-the-set).

   Order is agrirouter's, not the endpoint's. agrirouter MUST deliver the set so that a referenced object precedes the objects that reference it, as it does for catch-up on the live stream (see [Downtime and resume](#downtime-and-resume)); opt-in is dependency-closed (see [Routing and opt-in](#routing-and-opt-in)), so the target of every reference to a selected entity type is in the set, and an endpoint can apply each object as it arrives. A [weak reference](#weak-references) is the exception: its target may come later. That references resolve is the only property of the order an endpoint may rely on. The order itself is unspecified beyond that and may change in a later version of this document, so an endpoint MUST NOT depend on the position of one entity type relative to another, and SHOULD NOT read completeness of an entity type out of the order it receives objects in. An object arriving on the live stream may reference one the set has not delivered yet (see [A live change may reference what the set has not delivered](#a-live-change-may-reference-what-the-set-has-not-delivered)).
2. **`RECONCILING`.** agrirouter advances the state once it has sent the whole set, and closes the stream's HTTP response after it. The endpoint now reconciles the set against its own data, which includes resolving conflicts with its user and this might take some time.
3. **`LOADING_TO_AGRIROUTER`.** Set by the endpoint to confirm it has finished reconciliation and is sending the bindings it has produced (see [Identifier mapping](#identifier-mapping)). It then sends agrirouter any objects not yet in the SSOT and objects it changed while resolving conflicts. This state cannot be reached without firstly being in `RECONCILING`.
4. **`COMPLETED`.** Set by the endpoint once it has sent everything and agrirouter has stored it (see [Rate limiting](#rate-limiting)). From this point on, initial load is done and further changes are communicated on long-lived `/masterdata/events` stream.

The set is fixed when the load starts. An entity type opted in while the
endpoint is in any of these states restarts the load: the endpoint re-enters
`LOADING_FROM_AGRIROUTER` and the set is sent again, now including the new
type. What was loaded before arrives carrying the endpoint's `local_id`, the
identifier mapping being unaffected (see [Re-connection](#re-connection)), so the cost of the repeat is
bandwidth rather than reconciliation.

An initial-load stream carries **no delivery position**, because it delivers a
fixed set rather than a sequence of changes. agrirouter MUST NOT accept `Last-Event-ID`
on it, and a connection that drops before the set is complete is recovered by
connecting again and taking the set from the beginning.

An endpoint MUST NOT treat the response ending as proof that the set arrived: a
dropped connection ends it the same way an orderly completion does. What the set
having been sent is recorded in is the endpoint's state — agrirouter advances
it to `RECONCILING` only after sending everything — so an endpoint that finds it
still at `LOADING_FROM_AGRIROUTER` connects again and takes the set once more.

Because agrirouter advances the state before closing the response, that read is
conclusive as soon as the response ends: an endpoint reading
`LOADING_FROM_AGRIROUTER` there has genuinely been cut short and reconnects
immediately. It needs no delay before the read and no second read to rule out
having asked too early, and an endpoint MUST NOT poll the state waiting for a
set it has already seen the end of.

Entering `LOADING_FROM_AGRIROUTER` and advancing to `RECONCILING` are
agrirouter's; the two remaining transitions are the endpoint's. The split follows
what each side can observe and who is asking: agrirouter starts the load, on a
user's instruction and never on an application's, and declares the set sent, while
the endpoint declares reconciliation done and the push finished. The states
advance in that order, and agrirouter MUST reject any transition out of it.
Setting the state the endpoint is already in is not out of order: agrirouter MUST accept it and
answer with the current status, and where the request carries bindings it MUST
apply them again and report afresh which were rejected. An endpoint whose
confirmation went unanswered has no other way to learn whether its bindings were
recorded, the mapping not being readable (see
[Identifier mapping](#identifier-mapping)), so it repeats the confirmation.
`LOADING_FROM_AGRIROUTER` is not narrowed by any of this: it is refused from
every state including from itself, a state update being the only thing this
operation does. An endpoint has an initial-load
state only while at least one entity type is selected on it; there is no state for one that never had any, the
empty selection already saying that it does not participate.



An application that has lost its store outright, keeping no position and no
correspondence, is not covered by this and is not expected to be: such a loss is
a property of the application's whole store rather than of one endpoint, so it
would take every tenant and every endpoint with it, and re-onboarding is then the
proportionate answer. What that answer costs is a reconciliation: the identifier
mapping is keyed by the endpoint and is discarded with it (see
[Identifier mapping](#identifier-mapping)), so a re-onboarded endpoint is sent the
canonical set carrying no `local_id`s. Having lost its correspondence table as
well, the application reconciles by content, as on a first load.

Conflict detection during initial load, and its resolution, are the responsibility of
the **endpoint's own software**, which presents conflicts to the user. agrirouter
provides the canonical set to reconcile against; it does not adjudicate field-level
conflicts.

### Reporting that a user is needed

Resolution happens on a screen agrirouter cannot see, while the user who connected
the endpoint may well be looking at agrirouter. So an endpoint SHOULD report
that its reconciliation is waiting on a person — `awaiting_user`
on the initial-load resource — which agrirouter shows in place of its own "this
application is working through your data". agrirouter learns *that* a person is
needed and never what for: it is one bit per endpoint, not a conflict list.

- **It is raised on a resource of its own**, `PUT .../masterdata-initial-load/user-attention`, and not by updating the state. Reporting a user is not a transition, and an endpoint that had to name a state in order to report one would be naming a state it does not own: agrirouter may advance the endpoint between the object that surfaced the conflict and the request reporting it, which would make an accurate report an out-of-order transition. Naming no state, the report cannot be out of order and cannot race.
- **The endpoint raises it and agrirouter clears it**, on the two transitions the endpoint drives — the confirmation and the completion. There is nothing for an endpoint to lower it with. The step to `RECONCILING` MUST NOT clear it: that is agrirouter reporting it has finished sending, which asserts nothing about whether the user has finished deciding.
- **Every state before `COMPLETED` can carry it**, including while the set is still arriving, because conflicts surface object by object rather than only once the set is complete. Sending is no different: a rejected [non-unique mapping](#asymmetric-and-non-unique-mappings) or a [missing required attribute](#differing-requiredoptional-attributes) is a decision in the endpoint's software just the same. A completed load waits on nobody, so raising it then is refused.
- **Unset says nothing about the user.** It is ambiguous between having nothing to raise and not reporting at all, so it only ever upgrades what agrirouter shows, and an endpoint that omits it costs precision rather than correctness. Nothing in the protocol branches on it.

An application MAY also declare, as a `resolution_url` on the endpoint's
[declaration](#declaration-what-an-endpoint-can-exchange), where in its own
software the user resolves this endpoint's initial load.
agrirouter treats it as opaque, links to it while a user is awaited, and where
none is declared can only name the application. It is per endpoint rather than per
conflict: at the moment the route is created there is nothing to resolve yet, and
a location that is right only once the first conflict exists would have to be
declared then, which is exactly when nobody is there to declare it.

Reconciliation does not pause delivery. The application's live changes stream
belongs to the application and carries every endpoint it serves (see
[Downtime and resume](#downtime-and-resume)), so one user's deliberation MUST NOT
stall it. The consequence for the endpoint is that it reconciles against a set
that keeps changing under it, and the longer a conflict sits the likelier the
object it concerns has moved on.

### A live change may reference what the set has not delivered

The initial load stream, transporting the canonical set, and the live stream are each ordered so that references resolve
within each stream, but not across the 2 streams. Therefore an entity arriving on the live stream might reference another entity that inital load has not delivered yet.

A target of a selected entity type is late rather than absent, and the wait is bounded: being in the set,
it arrives before agrirouter advances the endpoint to `RECONCILING`.

An endpoint therefore:

- **SHOULD hold the referencing entity rather than request the target** while in `LOADING_FROM_AGRIROUTER`. This does not apply to a [weak reference](#weak-references): the entity is applied without waiting for its target.
- **[Requests](#requesting-objects-lazy-loading) the target** if it is still absent when inital load moves to `RECONCILING`. The set is complete there, so the referenced entity is genuinely not held.

One reference resolves neither by waiting nor by requesting: a target that is
[archived](#archived-objects-are-part-of-the-set) and that the endpoint
declined to create, both channels answering with the object it ignored. The
application leaves the reference unresolved and applies what it can of the
referencing object (see
[Differing required/optional attributes](#differing-requiredoptional-attributes)).

### The set is complete, including the application's own writes

The canonical set an endpoint receives includes objects whose current revision
the requesting application itself produced. [Origin suppression](#loop-prevention)
does not apply to initial load: it exists to keep an endpoint from being handed
a revision it already holds, and an endpoint taking the set has declared that
it does not know what it holds. Withholding those objects would leave a returning
application reporting them in **loading to agrirouter** as absent from the SSOT,
and agrirouter would mint a second canonical object for each — the failure the
next rule exists to prevent, arrived at by another route.

### Archived objects are part of the set

The canonical set an endpoint receives includes objects that are archived, each
carrying `archived: true`. They are current state — the present truth about the
entity is that it was archived — not the history this protocol
[does not keep](#what-this-protocol-is-and-is-not).

Omitting them would corrupt data rather than merely withhold it. A seeding
endpoint usually holds its own copy of the entity; receiving no canonical object
for it, the endpoint reports it in **loading to agrirouter** as one not yet in
the SSOT, and agrirouter creates a *second*, live canonical object for an
entity that already exists. Every other application then receives the
resurrection of something their user archived. The risk is highest exactly where
seeding matters most: an endpoint whose identifier mapping is gone, which no
longer recognises the entity by any identifier it holds.

An endpoint applies an archived object in the set as it does on any stream: see
[Receiving an archived object](#receiving-an-archived-object).

### Asymmetric and non-unique mappings

Systems do not always agree on entity granularity — for example two fields in one
system may correspond to a single field in another. Such n:1 correspondences are
not fully solvable by agrirouter, because the ambiguity exists even without
agrirouter in the loop.

The protocol therefore does not attempt to merge such objects automatically.
Instead, an endpoint MUST NOT send back one of its own local identifiers already
associated with a *different* object; agrirouter rejects the offending request (see
[Identifier mapping](#identifier-mapping)). This pushes resolution of a genuine n:1 situation to the
participating systems, which is the intended behaviour for this version.

Because resolution happens there, a rejection MUST carry what resolving it
requires. agrirouter MUST report, for each rejected binding:

- **which identifier is taken** — the endpoint's `local_id`, already denoting a different canonical object, or the canonical object, already known to that endpoint under a different `local_id`. The two are different problems in the endpoint's store and are not interchangeable;
- **the mapping that holds it** — the pair that stands. Both of its ends belong to the rejected endpoint itself, so naming it discloses nothing the endpoint does not already hold, and it is what lets the endpoint tell its user *which* of their records is in the way rather than only that something is.

Both MUST be machine-readable: the endpoint's handling differs by cause — some
rejections belong in front of a user, others must never reach one.

The same applies whether the binding was rejected singly or as one pair of an
[initial-load](#initial-load) confirmation; agrirouter MUST report a
bulk rejection per pair, since the endpoint has to resolve each on its own terms.

### Differing required/optional attributes

Systems disagree on which attributes are mandatory (one system may require a
farm on every field where another treats it as optional, or require an owner on
every farm where another records no parties). The **stricter
recipient** is responsible for handling data that does not meet its own
requirements — for example by asking the user to assign a fallback value.
agrirouter neither enforces one system's requirements on another nor drops data to
satisfy them.

### Downtime and resume

This section concerns the application's live changes stream,
`GET /masterdata/events`. The initial-load streams cannot be resumed.

A connection may be lost while changes accumulate on both sides. On reconnection,
an application resumes from the last event it last received and applied rather than
receiving everything again. That position is carried as `Last-Event-ID` header, is
distinct from the per-object `revision`, and MUST be derived from what the
application has durably applied rather than from what its stream client last read.

An application MAY apply events in parallel. Where it does, it applies complete out of
order, and the position it resends on resume MUST be the id of the earliest frame,
in the order the stream delivered them, that it has not yet applied. Ids are not
comparable by the application, so this is a matter of remembering delivery order
rather than of comparing ids. Applications should take care to store the event id
for resuming correctly, otherwise they would risk potential data loss after
resuming stream.

Event ids are opaque strings. This document does not define their structure,
which may change between implementations and versions of this document, and a
application MUST NOT interpret, compare, construct, or modify one. For
illustration only, an id may look like `v1.f8yQ_KL5hHBS.TBQjL_8GeXSs6TIxFzsdQQ`;
nothing in it is for the application to read.

An application MUST pass id via `Last-Event-ID` header exactly as agrirouter 
issued it in the `id:` field of an event. Event id will not always advance on
every frame: the same value may repeat across consecutive frames, as it does
throughout catch-up. Whatever id a frame carries is safe to resume from once that
frame and every frame before it have been applied; agrirouter never issues an id
that would skip an object the application has not been sent.

That includes the frames one object fans out into. An object entitled to several
of the application's endpoints is delivered as one frame per endpoint, all with
the same id. An application that resumes after applying only some of them is sent
all of them again, and applies the ones it already holds as no-ops (see
[Applying what agrirouter returns](#applying-what-agrirouter-returns)).

A resume position does not expire: agrirouter serves catch-up from the current
state of each entity rather than from a retained log of changes, so an arbitrarily
long absence is a larger catch-up rather than a failed one. The consequence is that
an application receives each changed entity once, carrying its current value, and
MUST NOT assume it observed every intermediate change to that entity.

Catch-up is ordered so that a referenced object precedes the objects that
reference it, whatever the order in which they were last changed, and agrirouter
marks its end with a `CAUGHT_UP` frame. That frame covers the catch-up as a whole
and names no entity type. The ordering guarantees only that references resolve as
objects arrive: an application SHOULD NOT read completeness of an entity type out of
the order it receives objects in, and SHOULD NOT treat the arrival of one type as a
statement about another. The order itself, beyond that guarantee, is agrirouter's
and may change in a later version of this document; an application MUST NOT depend
on it.

An application that connects **without sending `Last-Event-ID`**, or sends one
agrirouter cannot validate, is served as a first connection on this stream:
agrirouter delivers everything it is entitled to.

Omitting `Last-Event-ID` is consequently the widest way an application can ask for
data again on this stream: it re-delivers every object for every endpoint the
application holds, one frame per endpoint. An application that needs less asks for one endpoint's
canonical set (see
[Initial load](#initial-load)), or refetches objects
individually (see [Requesting objects (lazy loading)](#requesting-objects-lazy-loading)).

## Disconnection and re-connection

[Downtime and resume](#downtime-and-resume) covers an endpoint that is still a
application and merely offline. This section covers an endpoint whose
participation itself ends, and what it finds if it comes back.

Four distinct events end participation, at different scopes:

| Event | Scope |
|---|---|
| **Type opt-out** — an entity type no longer exchanged, the user having deselected it or the application having withdrawn it from the declaration | one entity type |
| **Route removal** — the endpoint's masterdata route removed | every entity type of that endpoint |
| **Endpoint removal** — the endpoint itself deleted from the tenant | the endpoint |
| **Masterdata reset** — the tenant's master data wiped by the user, see [Masterdata reset](#masterdata-reset) | the tenant |

What each discards:

| | Canonical objects | Identifier mapping | Initial-load state |
|---|---|---|---|
| Type opt-out | retained | **retained** | retained; discarded with the last entity type |
| Route removal | retained | **retained** | discarded |
| Endpoint removal | retained | **discarded** | discarded |
| Masterdata reset | **discarded** | **discarded** | discarded |

The initial-load state is per endpoint, so opting one of several entity types
out leaves it standing: the endpoint is still in step for what it remains opted
into. Opting the type back in restarts the load (see
[Routing and opt-in](#routing-and-opt-in)), which is what discarding the state
would have bought.

Canonical objects contributed by the endpoint are retained in every case except a
reset: they
are the tenant's data, held on the tenant's behalf, and other endpoints are
synchronizing against them.

The identifier mapping survives the first two for the same reason it survives
[archiving](#archiving) — it is agrirouter's record of what each endpoint
holds, not a property of the connection, and neither event ends the endpoint it
is keyed by (see
[Identifier mapping](#identifier-mapping)). Discarding it there would withhold
nothing: `agrirouter_id` is stable, so an application that kept its own
correspondence table would re-declare the same bindings on return, and only the
returning application would be worse off.

Endpoint removal is where that reasoning runs out. The mapping is the endpoint's,
so it ends with the endpoint, as the endpoint's initial-load state and route do:
with the endpoint gone no request resolves through those pairs again, and keeping
them would leave mappings with no owner. What keeps a re-onboarding cheap is the
application's own table instead (see [Identifier mapping](#identifier-mapping)).

### Re-connection

Opting a type back in, or re-creating the endpoint's masterdata route, runs a full
[initial load](#initial-load) of the endpoint, covering every entity
type it is opted into: agrirouter cannot enumerate what the endpoint missed while
it was not taking part, so it re-sends the canonical set rather than a delta.

Because the mapping survived, that set is delivered with each object carrying the
endpoint's own `local_id` (see [Identifier mapping](#identifier-mapping)), so
there is nothing to match: an application that still holds its data has nothing to
reconcile and nothing to bind. Reconciliation is only as large as the divergence
that accumulated while the endpoint was away.

An application that discarded its local copies in the meantime and wants a clean
start removes the endpoint and onboards it again: the mapping goes with the
endpoint, and the set arrives carrying no `local_id`s.

agrirouter marks a repeat load as such: an endpoint re-entering
`LOADING_FROM_AGRIROUTER` having previously reached `COMPLETED` carries the time
at which it did, on the initial-load resource. An application MUST NOT infer from
the arrival of a canonical set that it is a first connection — without the marker
it would blind-create local objects for data it already holds. The marker is on
the initial-load resource rather than on the stream because it is read once, when
a set starts arriving, and the delivery channel carries entities.

On return an application may assume only that it receives the **current** value of
each canonical object it is entitled to. Objects archived while it was away
arrive archived. Changes made by others while it was away are not enumerable: as
in [Downtime and resume](#downtime-and-resume), agrirouter keeps no log, so a
application that wants to show its user what changed in its absence must diff
against its own retained copy.

The retention above stops at the endpoint. An application that removes an endpoint
and onboards it again is a new endpoint to agrirouter, even under the same
`external_id`: it has no initial-load state and no repeat marker, and the set it is
then initially loaded with arrives carrying no `local_id`s. An application that
retained its correspondence table for that `external_id` knows better than the
missing marker says: it resolves the set by `agrirouter_id`, binds in bulk on the
confirmation, and creates locally only what its table does not name.

### Masterdata reset

A user can wipe a tenant's master data in agrirouter. No
operation in this protocol performs it, only the user can.

A reset discards, for the whole tenant, every canonical object, every
endpoint's identifier mapping, every endpoint's masterdata route, and every
initial-load state including the marker of a previous `COMPLETED` load. It is the only
hard removal from the SSOT. [Masterdata capabilities](#declaration-what-an-endpoint-can-exchange)
are retained, since they describe configuration rather than data.

agrirouter notifies, with one `RESET_MASTERDATA_SYNC` event on its
`/masterdata/events` stream, every application that has had an endpoint in the
tenant take part at some point (see
[Learning what an endpoint exchanges](#learning-what-an-endpoint-exchanges)),
whether or not that endpoint still exists. agrirouter therefore retains, per
application and tenant, that it took part, beyond the removal of its last
endpoint there. An endpoint whose masterdata route was removed kept its bindings
(see [Identifier mapping](#identifier-mapping)), and an application whose
endpoints were removed may have kept a correspondence table for them; the event
is how either learns that what it kept is stale. It is the one event the stream
carries for a tenant the application may no longer be routed to.

Example event (non-normative):

~~~ json
{
  "event_type": "RESET_MASTERDATA_SYNC",
  "tenant_id": "3a4b5c6d-7e8f-9012-3456-789abcdef012",
  "endpoints": [
    {
      "endpoint_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210",
      "external_id": "urn:my-app:endpoint:42"
    }
  ]
}
~~~

`endpoints` lists the receiving application's endpoints in the tenant, and is
empty where it has none left.

On receiving it, an application:

- MUST discard every binding it holds in the tenant, with the `revision` it keeps per object, and every correspondence table it retained for a removed endpoint there: none of them names anything in agrirouter any longer;
- MUST treat its endpoints in the tenant as opted into nothing, and discard its initial-load bookkeeping for them;
- MUST NOT delete or archive its local records. They are its user's data, and the reset ends the exchange, not the data validity.

Writes in the tenant are refused afterwards, since there is no route. A route the
user creates again runs an ordinary first [initial load](#initial-load): no
object carries a `local_id`, there is no repeat marker, and the application
reconciles and binds afresh.

agrirouter delivers the reset before any later `ROUTE_CHANGED` or object of the
tenant, catch-up included, and retains that the tenant was reset so that
catch-up from an earlier position restates it. An application MUST durably store
a position at or past the reset frame before it takes part in that tenant's
initial load again, by connecting to the initial-load stream or confirming
bindings. Otherwise a resume from an earlier position would deliver the reset
again after new bindings exist, and discard them.

## Writing an entity

A write must state what changes, not necessarily the whole object. The `content` of
the body of `PUT /masterdata/<types>/{local_id}` is applied to the canonical object
as a JSON Merge Patch ([RFC 7396](https://www.rfc-editor.org/rfc/rfc7396)):

- **Present:** an attribute carrying a value replaces the current one.
- **`null`:** the attribute is removed.
- **Absent:** the attribute is left as it is.

The same rules apply inside plain nested objects such as `_agmasync_soil`,
`contactInfo`, or `_agmasync_metadata`: `{"_agmasync_soil": {"ratingPoints": 62}}`
changes a field's soil rating points and keeps its soil type.
Arrays, [references](#references), and a farm's `_agmasync_address` are replaced whole instead, as a party's addresses are; for references a partial object means nothing on its own. A party's `_agmasync_details` merges like a
plain nested object while its `partyTypeCode` is unchanged, and every write that includes
`_agmasync_details` carries its `partyTypeCode`. A write that changes the `partyTypeCode` replaces `_agmasync_details`
whole, so no attribute of the other party type survives (see [Party details](#party-details)).

A field boundary's `boundary` merges like a plain nested object while its
`geometry` is unchanged, and a write whose `geometry` differs from the current
one replaces `boundary` whole. Geometries are compared in their canonical form
(see [Encoding](#encoding)). The creation method, the GNSS fields and
`gNSSDataQualityMetrics` describe how the previous geometry was recorded, so a
writer that changes the geometry without restating them removes them rather
than leaving them attached to a geometry they do not describe.

- On a write that creates the canonical object (see [Identifier mapping](#identifier-mapping)), `null` means the same as absent.
- A required attribute MUST be present, with a value, on every write, create or update. The required attributes are the subset every application supports, so an application always holds them.
- `null` for a required attribute, an envelope field, or `content.id` is rejected with `400`, as is a write without `archived` (see [Lifecycle](#lifecycle)).
- Canonical objects are always whole. What agrirouter delivers, on either stream and in the response to a write, carries every attribute the object has and never `null`. An attribute absent from a delivered object is unset.

This is what relaying amounts to. An application does not store, and does not send,
attributes it does not model: leaving them out of its writes keeps them for every
application that does. An application SHOULD therefore send every attribute it
models, `null` for those it holds empty, and omit everything else.

## Loop prevention

Bidirectional synchronization risks an "infinite loop" of echoed updates: A's
change is delivered to B, B's system emits it as a change, which is delivered back
to A, and so on. This is aggravated by systems that emit change notifications even
when nothing actually changed.

The protocol relies on the SSOT to break these loops:

- agrirouter MUST NOT echo a change back to the **endpoint** it originated from. The unit of suppression is the endpoint: agrirouter records the originating `source_endpoint_id` for every revision it produces and does not deliver an object back to the endpoint named there. A change made by one endpoint is still delivered to the application's other endpoints, each as its own frame. Where two of them are backed by one store the sibling may re-emit the object; that re-emission equals the current canonical revision and the no-op detection below drops it — but only once the sibling has **bound** its own identifier (see [Identifier mapping](#identifier-mapping)).
- agrirouter maintains the `revision` counter per canonical object. An incoming entity that does not actually change the canonical object (applying it leaves the current canonical revision as it is) MUST NOT create a new revision and MUST NOT be forwarded. This suppresses no-op "updates" from systems that notify unconditionally.
- Applications SHOULD avoid re-emitting an object they have just received without a genuine local change. Because some systems cannot guarantee this, agrirouter's origin-suppression and no-op detection are the authoritative safeguards and do not depend on well-behaved applications.

## Concurrency control

Two applications can edit the same entity at the same time, and an application can
edit an entity it read some time ago. Without a check, the later write silently
overwrites the earlier one. Every write to an existing canonical object is
therefore a **compare-and-swap** on `revision`: the application states the
revision it edited from — its **base revision** — and agrirouter applies the write
only if that base is the current revision.

The base travels in the `x-agrirouter-base-revision` request header, alongside the
`x-agrirouter-endpoint-id` header that names the acting endpoint. It is a header
rather than a body field because it is a precondition on the request, not part of
the entity: `revision` in the body remains assigned by agrirouter alone, and a
client-supplied revision is compared and discarded, never assigned (see
[Common envelope](#common-envelope)).

On a write that resolves to an existing object, agrirouter MUST proceed as follows:

- **Write that changes nothing.** Applied to the current canonical value, the write leaves it as it is. It succeeds as a no-op, whatever the base: no new revision, nothing forwarded (see [Loop prevention](#loop-prevention)). This is what makes it safe to retry a write whose outcome was not observed.
- **Base equal to the current revision.** The write is applied and produces the next revision.
- **Base behind the current revision.** The write is rejected with `412 Precondition Failed`, even where it changes only attributes that nobody else changed since the base (see [Not in MVP: automatic merge](#not-in-mvp-automatic-merge)).
- **Base absent.** The write is rejected with `428 Precondition Required`. Omitting the header would opt an application out of concurrency control, and the integrations least able to surface a conflict to a user are the ones most likely to omit it.
- **Base that agrirouter never issued for the object.** Rejected with `412`.

A create carries no base, there being no revision to compare against. A base on a
request that does not resolve to an existing object is rejected with `412`: the
application believes it is updating an object agrirouter does not know under that
`local_id` and creating one silently would be exactly the duplicate that binding exists to prevent.

Every outcome answers with the resulting revision: a success carries the canonical
object, a rejection carries the current revision. An application MUST take the
revision from the response rather than assume base + 1, and MUST apply a success
response as it applies a delivered object (see
[Applying what agrirouter returns](#applying-what-agrirouter-returns)). A no-op
answers with the current revision, which need not be base + 1. An application whose write was rejected
obtains the current object — from its stream, or by
[requesting it](#requesting-objects-lazy-loading) — rebases its change, and
writes again. Where the change cannot be rebased mechanically, the conflict is
surfaced to the user in the application's own software; agrirouter does not
adjudicate it.

An application therefore keeps the last known `revision` of every object it holds.
Where its primary store has nowhere to put it — typical of an integration that
cannot propagate a foreign counter into its own data model — it keeps the revision
alongside the store rather than inside it.

agrirouter does not need any prior revision to decide a write: the current
revision and its content are enough. It may keep prior revisions for its own
operation, but no rule in this protocol depends on them, and no operation serves
one (see [What this protocol is, and is not](#what-this-protocol-is-and-is-not)).

### Not in MVP: automatic merge

agrirouter could reconcile a stale write instead of rejecting it, by a
**three-way merge**: compare the changes from the base to the current revision
with the changes the write makes to the base, and where they touch different
attributes, apply the write on top of the current revision.
**This is out of scope for the MVP: a stale base is always a `412`.**

A merge at attribute level can produce an incorrect object. That two writes
touch different attributes does not make their changes independent: if one
application changes a person's first name and another, concurrently, the last
name, the merge yields a name neither application sent and that may belong to
nobody. The same holds for any attributes that only make sense together.
Merging correctly needs rules, per entity type, for which attributes belong
together, and that is not specified here. Rejecting a stale write is always
correct, and the application that receives the `412` rebases or asks its user.

The rules for applications already allow a merge to be added later without
breaking them: an application applies a write response as a delivered object,
guards apply by `revision`, and takes the revision from the response. A merged
response would be one more case of a response carrying content the application
did not send. The design considered for it is recorded in
[ADR 05](architecture/05-stale-reads.md#not-in-mvp-automatic-conflict-resolution).

## Rate limiting

agrirouter limits how many requests an application may send, and it may refuse
requests while it is overloaded. Both are temporary and say nothing about the
content of the request:

- **`429 Too Many Requests`**: the application is over its rate limit. The limit applies per application, across all its tenants and all operations. Its value is operational and not part of this protocol.
- **`503 Service Unavailable`**: agrirouter cannot take the request at the moment, whatever the application's own rate.

A `429` carries a `Retry-After` header with the number of seconds to wait. A `503`
may carry it.

An application that receives either:

- MUST treat the request as not yet done, and MUST NOT treat the object as refused.
- MUST keep retrying a write until agrirouter answers it with another status, and MUST NOT give up after a fixed number of attempts. An overload can last for minutes when many endpoints load at once.
- SHOULD wait at least the time in `Retry-After`. Where the header is absent, or the retry fails again, it SHOULD back off exponentially with random jitter, up to a maximum delay.
- SHOULD limit how many writes it has in flight at once, and SHOULD send live changes ahead of the objects of an initial load.

Retrying a write is safe, because a write that changes nothing is a no-op (see
[Concurrency control](#concurrency-control)). A newer local change to the object
replaces the write that is waiting.

An object is sent only after the objects it references are stored, so one object
that is given up on also keeps every object below it out of agrirouter.
Therefore an endpoint MUST NOT set its [initial load](#initial-load) to
`COMPLETED` while an object it holds could not be stored because of a `429`, a
`503`, or a missing answer. It stays in `LOADING_TO_AGRIROUTER` and keeps
retrying. agrirouter does not know what an endpoint holds, so it cannot detect the
gap, and nothing sends the object later. An object that agrirouter refuses for
its content or its mapping is not retried unchanged: the endpoint's software or
its user resolves it (see [Reporting that a user is needed](#reporting-that-a-user-is-needed)).

## Applying what agrirouter returns

Canonical objects reach an application on three channels: the live event stream, an
[initial-load](#initial-load) stream, and the
response to the application's own write. All carry the same thing — the
resulting canonical object — and an application MUST apply all three the same way. A
write response is not merely an acknowledgement. It is the only channel on which
the writing endpoint learns anything about the revision it just produced, since
[origin suppression](#loop-prevention) keeps that revision off its own stream,
and it carries state the application did not send: the attributes the write left
out and the agrirouter identifier assigned to a newly created object (see
[Concurrency control](#concurrency-control)).

Two rules follow:

- **Apply is guarded by `revision`.** Within one stream, order suffices: a later frame supersedes an earlier one. Across channels it does not, because a write response may be processed after a later stream frame has already been applied, and because the initial-load stream is ordered independently of the live stream — a canonical set frame may carry an older revision of an object than a live change already applied. An application MUST NOT apply an object whose `revision` is lower than the one it already holds for that object.
- **An unobserved outcome means the object is unknown.** An application whose write neither succeeded nor failed visibly — typically a connection lost after agrirouter had committed — MUST NOT assume the value it sent is the canonical one. It retries the write or [requests the object](#requesting-objects-lazy-loading); both answer with the current canonical state.

## Archiving

`POST /masterdata/<types>/{local_id}/archiving` signals that the acting endpoint
archived an entity locally. "Archiving" is intentionally generic: it covers archiving, deletion, or
any state in which that endpoint no longer considers the entity live. It is a
lifecycle transition of the canonical object (`archived` becomes `true`), **not** a
hard removal from the SSOT — the canonical object and its identifier mapping are
retained so that synchronization and references remain intact. The only hard
removal is a [masterdata reset](#masterdata-reset).

Archiving MUST be **idempotent**. The same entity may be archived more than
once (for example because several systems independently archive it, or a request
is retried). Archiving an entity that is already archived MUST succeed without
error and MUST NOT produce a new revision or a new outgoing notification.

The first archiving of an entity is a write like any other and is subject to
[concurrency control](#concurrency-control): it carries the revision it was made
from, and a concurrent edit to the entity is a conflict of which only one side
succeeds. On an entity that is already archived the base revision is ignored,
which is what the idempotency above requires.

### Lifecycle

A canonical object is archived or not. The write that creates it sets its
initial state from `archived`; after that, only archiving and
[unarchiving](#unarchiving) change it, and no `PUT` does.

- **Creating an object** with `archived: true` creates it archived in one write.
  An application that sends agrirouter a record it holds as archived MUST send it
  this way. Creating it not archived and archiving it afterwards would deliver it
  as not archived in between, and leave it so if the second call never happens.
- **Every other write** MUST carry the object's current `archived`. A write whose
  `archived` differs is rejected with `409` and a `LifecycleConflictError` carrying
  `current_archived`. agrirouter checks this before deciding whether the write is
  a no-op and before [concurrency control](#concurrency-control), so the same body
  always gets the same answer. The application decides whether it meant to
  archive or unarchive the object, or re-reads it, and writes again.
- **Writes to an archived object** are accepted under the ordinary rules and
  keep it archived: an application may correct an archived entity without
  reviving it.

### Unarchiving

`POST /masterdata/<types>/{local_id}/unarchiving` signals that the acting
endpoint unarchived an archived entity locally. It is the mirror image of
archiving, and the only way back from it: the canonical object is no longer
archived, and its content is unchanged. A new object never needs it, since
the write that creates it sets its state.

Unarchiving MUST be **idempotent**. Unarchiving an entity that is not archived
MUST succeed without error and MUST NOT produce a new revision or a new outgoing
notification. The first unarchiving of an archived entity is a write like any
other and is subject to [concurrency control](#concurrency-control); on an entity
that is not archived the base revision is ignored.

## Receiving an archived object

An archived object reaches an endpoint as a `MASTERDATA_CHANGED` frame carrying
`archived: true`, on the live stream as in an [initial load](#initial-load), and in
a write response. A receiver MUST read it and MUST NOT skip it on account of its
state, and MUST NOT treat it as an ordinary delivery of an object it does not
hold:

- if it recognises the object in its own store, it [binds](#identifier-mapping) its identifier and marks its own copy archived. Binding a dead object is worth doing: an unbound local copy is precisely what gets sent back as new later.
- if it does not recognise it, it ignores it and creates nothing. The rule that an absent `local_id` means "create it locally and bind" (see [Identifier mapping](#identifier-mapping)) is about objects the endpoint is expected to hold, and does not extend to one that is archived.

An endpoint that does not keep archived records MAY drop its copy instead of
marking it archived. It MUST NOT give that record's `local_id` to another record:
agrirouter keeps the binding, so a later write under that `local_id` would reach
the archived object, not create a new one. Keeping the identifier pair as a
tombstone (see [Identifier mapping](#identifier-mapping)) is the simplest way to
ensure that. Later frames for the object still carry its `local_id`: an archived
one the endpoint ignores, and an [unarchived](#unarchiving) one it may recreate
under the same identifier.

An object it holds that arrives with `archived: false` after being archived was
[unarchived](#unarchiving), and the receiver marks its own copy not archived again.

## Split and merge

Splitting a field into several, and merging several back into one, is a common
process — more so in Europe than in North America, and dependent on crop type.
This version carries no representation of it. A split is exchanged as a
[archiving](#archiving) of the original and the creation of the new
entities, a merge as the reverse, and applications converge on the correct
current set from those alone.

What is deliberately not exchanged is the *lineage*: which entities preceded
which. Recording it would serve continuity of data derived from a field — task
history, yield records, crop plans — and those entity types are
[out of scope for this version](#scope). It is deferred to the version that
carries them, so that it can be settled against a concrete consumer.

Deferred is not undecided, and the shape it returns in is fixed by what this
version already settles elsewhere:

- **Operation-agnostic.** References to the entities a given entity supersedes, with nothing on the wire distinguishing a split from a merge — a split names one predecessor on each successor, a merge names several on one, and neither needs an operation of its own. An application that does not model the distinction is unaffected by it.
- **Held by agrirouter, read-only to applications.** Lineage is a property of the canonical object, kept by agrirouter as the [identifier mapping](#identifier-mapping) is, not an attribute a sender restates on every write. Carried as an attribute, any application could overwrite or `null` it, and that change would be a new revision like any other, delivered to everyone.
- **Dereferenced on request.** A recipient receives the predecessors' identifiers, and [requests](#requesting-objects-lazy-loading) an entity it wants the content of. What comes back is that entity's *current* state — archived, if the split archived it — because current state is the only thing agrirouter serves.

## Requesting objects (lazy loading)

`POST /masterdata/<types>/requests` lets an application pull a single entity by
`agrirouter_id` rather than wait for it to arrive. agrirouter delivers the
corresponding object on the event stream if the requester is entitled to it under
the entity types selected on it (see [Routing and opt-in](#routing-and-opt-in)),
as a frame addressed to the requesting endpoint and carrying that endpoint's own
identifiers.

A requested object is delivered even when the requesting endpoint was its last
writer. [Origin suppression](#loop-prevention) keeps an endpoint's own
revisions off its stream because it already holds them; a request states the
opposite, that the endpoint does not hold the object, and refetching something
it wrote itself is the very case the operation exists for. Answering that with
`202` and silence would leave the application with no way back to its own data.

A request never widens what an application can see. Opt-in is the only filter on
delivery, so every object a request can return is one agrirouter would deliver
anyway. What it addresses is that *delivered* is not *held*:

- an application that lost an object locally refetches that object, rather than opting the entity type out and back in and taking a full initial load;
- during [initial load](#initial-load) an object arriving on the live stream may reference an object the initial-load stream has not delivered yet, the two streams being independent of each other. That target is in the set and arrives on its own, so a request should be performed only once the set is complete (see [A live change may reference what the set has not delivered](#a-live-change-may-reference-what-the-set-has-not-delivered));
- an application holding an object whose reference target, of an entity type selected on it, it does not hold requests that target, creates it locally, and binds it, which is what makes the referencing object writable again (see [References](#references)).

A request is per entity type. Every reference slot has a fixed entity type, so
the reference alone tells an application which request to make.

A request is the right shape only when the application knows which objects it
wants. One that has lost enough of them that naming each is impractical asks for
the endpoint's whole canonical set again instead (see
[Initial load](#initial-load)), and one that has lost its
delivery position as well takes everything (see
[Downtime and resume](#downtime-and-resume)).

# Security considerations

Transport authentication, authorization, and confidentiality are provided by the
agrirouter platform: master-data traffic travels over the same authenticated,
access-controlled channels as other agrirouter traffic, and the HTTP surface in
`openapi.yaml` is protected by OAuth 2.0 [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) bearer tokens.

Beyond transport, two protocol-level concerns are relevant. First, the routing
opt-in of [Routing and opt-in](#routing-and-opt-in) is itself a security control: because attaching an endpoint to
a master-data network can expose a user's parties, farms, and field boundaries to
that endpoint, master-data routes MUST be created only through explicit,
per-endpoint, per-entity opt-in, never by default routing. Second, opt-in is the
**only** filter on what an endpoint receives: an endpoint opted into an entity
type receives every canonical object of that type in the exchange, and no
attribute inside a synchronized object narrows that (see [Farm](#farm)). The set
of entity types a user opts an endpoint into therefore defines exactly what
master data that endpoint is exposed to.

A [masterdata reset](#masterdata-reset) is likewise a user's control and is not
reachable through this protocol: an application can neither perform nor request
one.

That set is the user's [selection](#selection-what-an-endpoint-does-exchange)
and never the application's
[declaration](#declaration-what-an-endpoint-can-exchange). The split of the two
is what keeps this a user's control: the declaration is the only one of the two
an application writes, and it can bound the selection but MUST NOT widen it, so
declaring a further entity type exposes nothing until a user selects it. The
selection is not writable through this protocol.

That statement is about master data, and is deliberately not a claim about the
platform. An application that holds an endpoint in a tenant can already enumerate
that tenant's other endpoints — their names, types, owning applications, and
capabilities — through ordinary agrirouter platform APIs, whether or not it takes
part in master-data exchange. This protocol neither widens nor narrows that.

What it does add, and therefore must bound, is per-object identifiers. An
endpoint's `local_id` is an application's internal primary key for one of the
user's records; disclosing it to a peer is finer-grained than anything the platform
exposes, scales with the size of the dataset rather than with the number of
endpoints, and lets one application correlate another's records across the
tenant. It buys synchronization nothing, since receivers resolve through
`agrirouter_id`. Hence the rule in
[Identifier mapping](#identifier-mapping): **a delivered object carries the
receiving endpoint's own local identifiers and no other endpoint's**, in its own
`id` and in every reference within it.

Field boundaries and party contact details are personal and commercially
sensitive data. Applications SHOULD expose only the data necessary for
synchronization and SHOULD honour archiving promptly.


