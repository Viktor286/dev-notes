# Adopting JSON:API as Our Unified API Contract

> **Status:** Draft — For Review  
> **Date:** March 2026  
> **Audience:** Engineering, Architecture, Product

---

## Summary

We are merging two products into one application. Both have their own API conventions, response shapes, and patterns. This document proposes adopting [JSON:API](https://jsonapi.org) as a shared contract between our React frontend and Flask backend during the merge. The goal is to bring consistency to the API surface and improve client-side caching, which should reduce infrastructure costs over time.

---

## Table of Contents

- [Where We Are Today](#where-we-are-today)
- [The Opportunity](#the-opportunity)
- [What is JSON:API?](#what-is-jsonapi)
- [How It Fits Our Stack](#how-it-fits-our-stack)
- [Consistency at Scale](#consistency-at-scale)
- [Caching and Cost Savings](#caching-and-cost-savings)
- [Frontend Integration](#frontend-integration)
- [Backend Integration](#backend-integration)
- [Risks and Tradeoffs](#risks-and-tradeoffs)
- [Alternatives We Considered](#alternatives-we-considered)
- [Rollout Plan](#rollout-plan)
- [How We'll Measure Success](#how-well-measure-success)

---

## Where We Are Today

We have two products, each with its own backend API. Both use Flask + SQLAlchemy and serve a React frontend with Tanstack Query, but beyond that the conventions diverge.

|  | Product A | Product B |
|---|---|---|
| API style | Custom REST, nested payloads | Custom REST, flat payloads |
| Response shape | Varies per endpoint | Partially standardized |
| Pagination | offset / limit | cursor-based |
| Error format | Ad hoc | Ad hoc |

The frontend teams have built separate adapters, type definitions, and caching strategies for each product. This has worked, but maintaining two sets of conventions in a single app adds ongoing overhead.

---

## The Opportunity

During the merge, most API endpoints will need to be revisited anyway — consolidated, refactored, or rewired. That makes this a reasonable moment to introduce a shared standard, since the incremental cost of conforming responses to a specification is lower when the code is already being changed.

If we skip this step now, we would likely end up with one application that uses two different API conventions internally. Aligning them after the merge would be a separate effort with its own cost.

---

## What is JSON:API?

[JSON:API](https://jsonapi.org) is an open specification (v1.1) that defines how a JSON API should structure its requests and responses. It is not a framework or library — it is a set of conventions both client and server agree to follow.

It covers areas where our two products currently differ:

- **Resource identity** — every resource has a `type` and `id`
- **Relationships** — a consistent way to express links between resources
- **Compound documents** — fetch related resources in one request (`?include=author,comments`)
- **Sparse fieldsets** — request only the fields you need (`?fields[articles]=title,createdAt`)
- **Sorting, filtering, pagination** — standardized query parameters
- **Error objects** — structured errors with status, title, detail, and source pointer

A typical response:

```json
{
  "data": {
    "type": "orders",
    "id": "42",
    "attributes": {
      "total": 99.00,
      "status": "shipped"
    },
    "relationships": {
      "customer": {
        "data": { "type": "people", "id": "7" }
      }
    }
  },
  "included": [
    {
      "type": "people",
      "id": "7",
      "attributes": { "name": "Jane Doe" }
    }
  ]
}
```

The same structure applies to every resource type. That predictability is what makes it useful as a contract.

---

## How It Fits Our Stack

```
┌─────────────────────────────────────────┐
│   React  /  React Router  /  Tailwind   │
├─────────────────────────────────────────┤
│   Tanstack Query  +  Valibot Schemas    │
├═════════════════════════════════════════╡
│          JSON:API Contract              │  ← the new layer
├═════════════════════════════════════════╡
│   Flask  +  JSON:API Serialization      │
├─────────────────────────────────────────┤
│   SQLAlchemy  /  Unified Data Models    │
└─────────────────────────────────────────┘
```

Nothing in the existing stack is being replaced. The proposal is to add a contract layer between what we already have. Flask still serves the API. Tanstack Query still manages the cache. The change is that both sides follow the same set of conventions for how data is shaped.

---

## Consistency at Scale

Without a shared standard, every new endpoint involves a set of small design decisions: how to name fields, how to represent relationships, how to paginate, how to report errors. Over time, the number of local conventions grows with the number of endpoints. Each variation requires its own handling on the frontend.

With the merge, we inherit two sets of these conventions rather than one.

JSON:API removes most of these decisions by codifying them in the spec:

| Decision | Today (varies) | With JSON:API |
|---|---|---|
| Resource identity | `id`, `_id`, `uuid` — depends | Always `{ type, id }` |
| Relationships | Nested objects, foreign keys, URLs | Uniform `relationships` object |
| Error format | `{ error: "..." }`, `{ message, code }` | Structured `errors` array |
| Pagination | offset/limit or cursor — depends | Standardized `links` + `meta` |
| Fetching related data | Nested, separate calls, varies | `?include=` parameter |

On the frontend, this means moving from per-endpoint adapters toward a single generic fetch layer, one error handling path, and a shared set of Tanstack Query conventions.

On the backend, new endpoints become more declarative — define the resource schema, and the serialization library handles the JSON:API structure.

---

## Caching and Cost Savings

Each API call has a cost: compute (Flask processing, database queries), infrastructure (containers, load balancers), and data transfer. These costs grow with the user base unless offset by caching.

Effective client-side caching depends on the client being able to predict when two requests will return the same data. With inconsistent response shapes, that prediction is difficult, and caching tends to be either too aggressive or too conservative.

JSON:API helps in a few specific ways.

### Compound documents reduce request volume

A dashboard showing an order with 10 line items, each linked to a product, currently requires something like 1 + 10 + 10 = 21 requests. With `?include=lineItems,lineItems.product`, that becomes 1 request.

Across different view types, the estimated reduction:

| View | Requests today | With JSON:API | Reduction |
|---|---|---|---|
| Dashboard composite | 15–25 | 2–3 | ~85% |
| Detail view with relations | 5–12 | 1 | ~90% |
| Paginated list | 1–2 per page | 1 per page | ~50% |
| Search / filter | 2–5 | 1 | ~70% |

These are estimates. Actual numbers will depend on our specific views and usage patterns.

### Sparse fieldsets reduce payload size

A list view that only needs `title` and `createdAt` can request `?fields[articles]=title,createdAt` rather than receiving the full resource. Depending on the resource, this could reduce payload size meaningfully — less data on the wire, less memory in the browser, less serialization work on the server.

### Cache keys become predictable

With JSON:API, every request is fully described by its URL parameters. Tanstack Query cache keys become a direct function of the request:

```ts
queryKey: ["articles", { include, fields, filter, sort, page }]
```

This removes ambiguity around cache key construction and makes invalidation more precise — a mutation on articles can invalidate article caches without touching unrelated resources.

### Expected impact

Similar SaaS platforms that have adopted compound-document APIs report:

- 40–70% fewer API requests per user session
- 30–50% smaller average payloads

These are industry-reported ranges, not guarantees. We would need to measure our own baseline and track improvements. The savings do tend to grow proportionally with the user base.

---

## Frontend Integration

The frontend integration follows four layers:

| Layer | Responsibility |
|---|---|
| **Schema** | Valibot schemas defining the expected shape of each resource. Provides TypeScript types and runtime validation. |
| **Transport** | A generic `jsonApiFetch` function that handles content negotiation, response parsing, validation, and error extraction. |
| **Query** | Tanstack Query hooks wired to the transport layer. Cache keys derived from JSON:API parameters. |
| **Component** | React components consuming typed, validated data. No direct fetch calls or response parsing. |

We chose Valibot over Zod for its smaller bundle size (~1KB vs ~13KB gzipped) and tree-shakable design. Both provide runtime validation and type inference; Valibot does it with a lighter footprint.

A typical hook:

```ts
function useArticles(page: number) {
  const options = {
    include: ["author"],
    fields: { articles: ["title", "createdAt"], people: ["name"] },
    sort: ["-createdAt"],
    page: { number: page, size: 10 },
  };

  return useQuery({
    queryKey: ["articles", options],
    queryFn: () => jsonApiFetch(buildJsonApiUrl("articles", options), ArticleListSchema),
  });
}
```

Each query gets correct caching, runtime validation, and TypeScript types through the shared infrastructure rather than per-endpoint wiring.

---

## Backend Integration

On the Flask side, we would add a JSON:API serialization layer (e.g. `flask-rest-jsonapi` or `marshmallow-jsonapi`) between SQLAlchemy models and HTTP responses.

The migration would follow three phases, aligned with the merge timeline:

| Phase | What happens |
|---|---|
| **Phase 1** | New unified endpoints are built JSON:API-compliant from the start. |
| **Phase 2** | As existing endpoints from both products get consolidated during the merge, they adopt JSON:API as part of that work. |
| **Phase 3** | Remaining legacy endpoints get a thin JSON:API adapter wrapper so the frontend can treat everything uniformly while backend teams complete the migration. |

JSON:API supports non-breaking evolution through additive changes. New fields and relationships do not break existing clients, especially when clients use sparse fieldsets and only receive what they request. This reduces the need for explicit API versioning.

---

## Risks and Tradeoffs

| Risk | Impact | How we'd address it |
|---|---|---|
| **Learning curve** | Engineers need to learn the spec. | The spec is relatively short. We would provide internal examples and a shared library to reduce ramp-up time. |
| **Migration effort** | Converting endpoints takes work. | The phased approach piggybacks on merge work that's already planned. The adapter layer in Phase 3 handles stragglers. |
| **Verbose responses** | JSON:API adds structural metadata to responses. | Sparse fieldsets offset the added structure. Compound documents reduce total request count. Gzip compression helps with the rest. |
| **Spec constraints** | Some patterns may not fit the spec well. | JSON:API supports extensions and meta objects for edge cases. For non-RESTful operations, specific RPC-style endpoints can be exempted. |

None of these are trivial, but they seem manageable given the phased approach and the fact that merge work is already creating the context for these changes.

---

## Alternatives We Considered

| Approach | Assessment |
|---|---|
| **Keep status quo** | Avoids upfront cost, but means maintaining two conventions indefinitely. Caching remains ad hoc. Becomes harder to address over time. |
| **Internal style guide** | More flexible, but enforced only through code review. Convention drift is likely. No ecosystem tooling to lean on. |
| **GraphQL** | More powerful query model, but requires a fundamentally different backend architecture. The migration cost is significant relative to where we are now. Worth revisiting in the future, but likely more than we need at this stage. |
| **JSON:API** | Standardized, REST-compatible, can be adopted incrementally, has library support for both our stacks. Seems like a reasonable fit for our current constraints. |

---

## Rollout Plan

| Phase | When | Deliverables |
|---|---|---|
| **Phase 0** | Weeks 1–2 | Decision finalized. Shared frontend library (fetch wrapper, Valibot base schemas, Tanstack Query hooks). Backend serialization library set up in Flask. |
| **Phase 1** | Weeks 3–6 | 2–3 reference endpoints built end-to-end. Full stack validated. Patterns documented. |
| **Phase 2** | Weeks 7–16 | Endpoints migrated as part of merge work. Request reduction tracked. Schemas refined per resource. |
| **Phase 3** | Weeks 17–20 | Adapter layer for remaining legacy endpoints. Frontend fully on generic hooks. Old per-endpoint adapters deprecated. |
| **Steady state** | Ongoing | New endpoints follow JSON:API by default. Runtime validation catches regressions. Caching metrics tracked. |

---

## How We'll Measure Success

| Metric | Baseline | Target |
|---|---|---|
| API requests per user session | To be measured | 40–60% reduction |
| Avg response payload size | To be measured | 30–50% reduction |
| Frontend adapter code | ~N unique adapters | 1 generic adapter |
| API-related bug reports | To be measured | Decrease |
| Time to build a new endpoint | To be measured | Reduced via declarative patterns |

---

## Proposed Next Step

We would suggest starting with Phase 0 — setting up the shared libraries and building a few reference endpoints. After Phase 1, we can review the results and decide whether to continue with the broader rollout.