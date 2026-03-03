Yes, JSON:API is a well-known specification for building APIs that use JSON as their data format. It defines a standardized way for clients and servers to exchange resources, aiming to reduce the number of requests and the amount of data transmitted.

Some key aspects of the spec include:

**Resource structure** — Every resource has a `type` and `id`, and its attributes and relationships are clearly separated. A typical response looks something like:

```json
{
  "data": {
    "type": "articles",
    "id": "1",
    "attributes": {
      "title": "Hello World"
    },
    "relationships": {
      "author": {
        "data": { "type": "people", "id": "9" }
      }
    }
  }
}
```

**Compound documents** — You can include related resources in an `included` array alongside the primary data, which helps avoid the "N+1 request" problem common in REST APIs.

**Sparse fieldsets** — Clients can request only the specific fields they need using query parameters like `?fields[articles]=title,body`.

**Sorting, filtering, and pagination** — The spec provides conventions for these common operations via query parameters.

**Content negotiation** — It uses the media type `application/vnd.api+json`.

It occupies an interesting middle ground between fully custom REST APIs and something like GraphQL. It gives you a lot of the flexibility of GraphQL (fetching related resources, requesting specific fields) while staying within the REST paradigm.

Is there something specific about JSON:API you're working with or curious about?

---

Here's how a complex JSON:API request might look when combining all of those features:

```
GET /articles?include=author,comments&fields[articles]=title,body,createdAt&fields[people]=name&filter[author]=5&filter[status]=published&sort=-createdAt,title&page[number]=2&page[size]=10
```

Let me break that down piece by piece:

**Include (related resources)**
`include=author,comments` — fetch the related author and comments alongside each article, avoiding extra round trips.

**Sparse fieldsets**
`fields[articles]=title,body,createdAt` — only return these three fields for articles.
`fields[people]=name` — only return the name for any people resources (the included authors).

**Filtering**
`filter[author]=5` — only articles by author with id 5.
`filter[status]=published` — only published articles.

**Sorting**
`sort=-createdAt,title` — sort by `createdAt` descending (the `-` prefix), then by `title` ascending as a tiebreaker.

**Pagination**
`page[number]=2&page[size]=10` — second page, 10 items per page.

The response would look something like this:

```json
{
  "data": [
    {
      "type": "articles",
      "id": "42",
      "attributes": {
        "title": "Understanding JSON:API",
        "body": "JSON:API is a specification...",
        "createdAt": "2025-03-01T10:00:00Z"
      },
      "relationships": {
        "author": {
          "data": { "type": "people", "id": "5" }
        },
        "comments": {
          "data": [
            { "type": "comments", "id": "100" },
            { "type": "comments", "id": "101" }
          ]
        }
      }
    }
  ],
  "included": [
    {
      "type": "people",
      "id": "5",
      "attributes": {
        "name": "Jane Doe"
      }
    },
    {
      "type": "comments",
      "id": "100",
      "attributes": {
        "body": "Great article!"
      }
    },
    {
      "type": "comments",
      "id": "101",
      "attributes": {
        "body": "Very helpful, thanks."
      }
    }
  ],
  "meta": {
    "totalPages": 8,
    "totalItems": 74
  },
  "links": {
    "self": "/articles?page[number]=2&page[size]=10",
    "first": "/articles?page[number]=1&page[size]=10",
    "prev": "/articles?page[number]=1&page[size]=10",
    "next": "/articles?page[number]=3&page[size]=10",
    "last": "/articles?page[number]=8&page[size]=10"
  }
}
```

A few things worth noting:

The `links` object provides full pagination navigation so the client doesn't have to construct URLs manually. The `meta` object is a good place for total counts and other aggregate info. And notice how the `included` array is flat — even though comments and people are different resource types, they all live in the same array, deduplicated by `type` + `id`.

One caveat: the spec intentionally leaves the exact syntax for `filter` open-ended, so different implementations handle things like range filters, OR conditions, or nested filters differently. Some use bracket syntax like `filter[createdAt][gte]=2025-01-01`, others adopt custom conventions.

---

Absolutely, they pair together really well. React Query handles the **fetching, caching, and state management** layer, while JSON:API defines the **shape of the data** coming back. They don't conflict at all — they operate at different levels.

Here's how it might look in practice:

**Basic setup — a helper to build JSON:API URLs**

```ts
function buildJsonApiUrl(resource: string, options?: {
  include?: string[];
  fields?: Record<string, string[]>;
  filter?: Record<string, string>;
  sort?: string[];
  page?: { number: number; size: number };
}) {
  const params = new URLSearchParams();

  if (options?.include) params.set("include", options.include.join(","));
  if (options?.fields) {
    for (const [type, f] of Object.entries(options.fields)) {
      params.set(`fields[${type}]`, f.join(","));
    }
  }
  if (options?.filter) {
    for (const [key, val] of Object.entries(options.filter)) {
      params.set(`filter[${key}]`, val);
    }
  }
  if (options?.sort) params.set("sort", options.sort.join(","));
  if (options?.page) {
    params.set("page[number]", String(options.page.number));
    params.set("page[size]", String(options.page.size));
  }

  return `/api/${resource}?${params.toString()}`;
}
```

**Fetcher that normalizes the JSON:API response**

```ts
async function jsonApiFetch<T>(url: string): Promise<{
  data: T;
  included?: any[];
  meta?: any;
}> {
  const res = await fetch(url, {
    headers: { Accept: "application/vnd.api+json" },
  });
  if (!res.ok) throw new Error(`API error: ${res.status}`);
  return res.json();
}
```

**Using it with `useQuery`**

```tsx
function useArticles(page: number) {
  const url = buildJsonApiUrl("articles", {
    include: ["author", "comments"],
    fields: {
      articles: ["title", "body", "createdAt"],
      people: ["name"],
    },
    filter: { status: "published" },
    sort: ["-createdAt"],
    page: { number: page, size: 10 },
  });

  return useQuery({
    queryKey: ["articles", { page }],
    queryFn: () => jsonApiFetch(url),
  });
}
```

**In a component**

```tsx
function ArticleList() {
  const [page, setPage] = useState(1);
  const { data, isLoading, error } = useArticles(page);

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading articles</p>;

  // Resolve included resources
  const findIncluded = (type: string, id: string) =>
    data.included?.find((r) => r.type === type && r.id === id);

  return (
    <div>
      {data.data.map((article) => {
        const author = findIncluded("people", article.relationships.author.data.id);
        return (
          <article key={article.id}>
            <h2>{article.attributes.title}</h2>
            <p>By {author?.attributes.name}</p>
          </article>
        );
      })}

      <button onClick={() => setPage((p) => p - 1)} disabled={page === 1}>
        Previous
      </button>
      <button onClick={() => setPage((p) => p + 1)}>
        Next
      </button>
    </div>
  );
}
```

**A few tips for making them work well together:**

**Query keys should reflect all parameters** — include filter, sort, page, etc. in the query key so React Query caches and refetches correctly. Something like `["articles", { page, filter, sort }]`.

**Prefetching the next page** works great here:
```ts
const queryClient = useQueryClient();

useEffect(() => {
  const nextUrl = buildJsonApiUrl("articles", { page: { number: page + 1, size: 10 } });
  queryClient.prefetchQuery({
    queryKey: ["articles", { page: page + 1 }],
    queryFn: () => jsonApiFetch(nextUrl),
  });
}, [page]);
```

**Normalizing the `included` array** can get tedious in larger apps. Libraries like `jsonapi-serializer` or `kitsu-core` can flatten JSON:API responses into a more conventional nested structure, which makes them easier to work with inside components. You'd run that normalization inside your `queryFn` before returning the data.

**Mutations** work naturally too — `useMutation` for POST/PATCH/DELETE, just serialize the body in JSON:API format:

```ts
const createArticle = useMutation({
  mutationFn: (newArticle) =>
    fetch("/api/articles", {
      method: "POST",
      headers: {
        "Content-Type": "application/vnd.api+json",
        Accept: "application/vnd.api+json",
      },
      body: JSON.stringify({
        data: {
          type: "articles",
          attributes: newArticle,
        },
      }),
    }),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ["articles"] }),
});
```

So in short: React Query doesn't care what shape your API returns — it just manages the async state. JSON:API just defines that shape. They're complementary, not competing.

---

Pretty much, yes. Since JSON:API standardizes the URL structure, the "dimensions" of your cache fall out naturally from the spec. Every parameter that can change the response becomes a part of your query key:

```ts
// The query key is essentially a mirror of the JSON:API contract
queryKey: [
  "articles",          // resource type
  {
    include: ["author"],
    fields: { articles: ["title"], people: ["name"] },
    filter: { status: "published" },
    sort: ["-createdAt"],
    page: { number: 2, size: 10 },
  }
]
```

Change any one of those and you get a different cache entry, which is exactly right — because the server would return different data.

This is actually one of the nice things about pairing them. With a custom REST API, developers often argue about what the query keys should be, or forget to include a parameter and end up with stale cache bugs. With JSON:API, the contract removes that ambiguity. You could even automate it:

```ts
function useJsonApi<T>(resource: string, options?: JsonApiOptions) {
  const url = buildJsonApiUrl(resource, options);

  return useQuery({
    queryKey: [resource, options ?? {}],
    queryFn: () => jsonApiFetch<T>(url),
  });
}
```

Now every call site gets correct caching for free — no one has to think about key construction.

The one nuance is **invalidation**. React Query lets you do fuzzy matching, which pairs nicely with this pattern. If you mutate an article, you can invalidate broadly with `["articles"]` and it wipes every cached variation (different pages, filters, sorts), or narrowly target a specific combination. That hierarchy comes for free from the resource type being the first element in the key.

So, the JSON:API contract essentially becomes your cache topology.

---

Great idea. Since JSON:API has a well-defined response structure, you can build a generic Valibot schema that validates any JSON:API response and then layer resource-specific schemas on top. Here's how I'd approach it:

**Base JSON:API schemas — the stable contract**

```ts
// schemas/jsonapi.ts
import * as v from "valibot";

// Every resource object has this shape
const ResourceIdentifier = v.object({
  type: v.string(),
  id: v.string(),
});

const Relationship = v.object({
  data: v.union([
    ResourceIdentifier,
    v.array(ResourceIdentifier),
    v.null_(),
  ]),
});

const ResourceObject = v.object({
  type: v.string(),
  id: v.string(),
  attributes: v.optional(v.record(v.string(), v.unknown())),
  relationships: v.optional(v.record(v.string(), Relationship)),
});

const ErrorObject = v.object({
  status: v.optional(v.string()),
  title: v.optional(v.string()),
  detail: v.optional(v.string()),
  source: v.optional(v.object({
    pointer: v.optional(v.string()),
    parameter: v.optional(v.string()),
  })),
});

const Links = v.record(
  v.string(),
  v.union([v.string(), v.null_()])
);

// Top-level JSON:API response — the core contract
export const JsonApiResponse = v.object({
  data: v.union([ResourceObject, v.array(ResourceObject)]),
  included: v.optional(v.array(ResourceObject)),
  meta: v.optional(v.record(v.string(), v.unknown())),
  links: v.optional(Links),
});

export const JsonApiErrorResponse = v.object({
  errors: v.array(ErrorObject),
});

export type JsonApiResponse = v.InferOutput<typeof JsonApiResponse>;
```

**Resource-specific schemas — your domain layer**

```ts
// schemas/articles.ts
import * as v from "valibot";

export const ArticleAttributes = v.object({
  title: v.string(),
  body: v.string(),
  createdAt: v.pipe(v.string(), v.isoTimestamp()),
  status: v.picklist(["draft", "published", "archived"]),
});

export const PersonAttributes = v.object({
  name: v.string(),
  email: v.pipe(v.string(), v.email()),
});

export const CommentAttributes = v.object({
  body: v.string(),
  createdAt: v.pipe(v.string(), v.isoTimestamp()),
});

export type ArticleAttributes = v.InferOutput<typeof ArticleAttributes>;
export type PersonAttributes = v.InferOutput<typeof PersonAttributes>;
```

**A typed JSON:API resource builder**

This is the key piece — a generic that combines the base structure with specific attributes:

```ts
// schemas/factory.ts
import * as v from "valibot";

export function typedResource<T extends v.ObjectSchema<any, any>>(
  resourceType: string,
  attributesSchema: T,
) {
  return v.object({
    type: v.literal(resourceType),
    id: v.string(),
    attributes: attributesSchema,
    relationships: v.optional(v.record(v.string(), v.object({
      data: v.union([
        v.object({ type: v.string(), id: v.string() }),
        v.array(v.object({ type: v.string(), id: v.string() })),
        v.null_(),
      ]),
    }))),
  });
}

export function typedListResponse<T extends v.ObjectSchema<any, any>>(
  resourceSchema: T,
) {
  return v.object({
    data: v.array(resourceSchema),
    included: v.optional(v.array(v.object({
      type: v.string(),
      id: v.string(),
      attributes: v.record(v.string(), v.unknown()),
    }))),
    meta: v.optional(v.record(v.string(), v.unknown())),
    links: v.optional(v.record(v.string(), v.union([v.string(), v.null_()]))),
  });
}

export function typedSingleResponse<T extends v.ObjectSchema<any, any>>(
  resourceSchema: T,
) {
  return v.object({
    data: resourceSchema,
    included: v.optional(v.array(v.object({
      type: v.string(),
      id: v.string(),
      attributes: v.record(v.string(), v.unknown()),
    }))),
  });
}
```

**Composing them for a specific endpoint**

```ts
// schemas/endpoints/articles.ts
import { typedResource, typedListResponse, typedSingleResponse } from "../factory";
import { ArticleAttributes, PersonAttributes } from "../articles";

export const ArticleResource = typedResource("articles", ArticleAttributes);
export const PersonResource = typedResource("people", PersonAttributes);

export const ArticleListResponse = typedListResponse(ArticleResource);
export const ArticleSingleResponse = typedSingleResponse(ArticleResource);

export type ArticleListResponse = v.InferOutput<typeof ArticleListResponse>;
export type ArticleSingleResponse = v.InferOutput<typeof ArticleSingleResponse>;
```

**Validated fetcher — plugs into React Query**

```ts
// lib/jsonApiFetch.ts
import * as v from "valibot";
import { JsonApiErrorResponse } from "../schemas/jsonapi";

export async function jsonApiFetch<T>(
  url: string,
  schema: v.BaseSchema<unknown, T, v.BaseIssue<unknown>>,
): Promise<T> {
  const res = await fetch(url, {
    headers: { Accept: "application/vnd.api+json" },
  });

  const json = await res.json();

  if (!res.ok) {
    const errorResult = v.safeParse(JsonApiErrorResponse, json);
    if (errorResult.success) {
      throw new JsonApiError(errorResult.output.errors);
    }
    throw new Error(`API error: ${res.status}`);
  }

  // This is where runtime validation happens
  return v.parse(schema, json);
}

class JsonApiError extends Error {
  constructor(public errors: Array<{ title?: string; detail?: string }>) {
    const msg = errors.map((e) => e.detail ?? e.title ?? "Unknown error").join(", ");
    super(msg);
    this.name = "JsonApiError";
  }
}
```

**Final hook — everything tied together**

```ts
// hooks/useArticles.ts
import { useQuery } from "@tanstack/react-query";
import { jsonApiFetch } from "../lib/jsonApiFetch";
import { buildJsonApiUrl, type JsonApiOptions } from "../lib/buildJsonApiUrl";
import { ArticleListResponse } from "../schemas/endpoints/articles";

export function useArticles(page: number) {
  const options: JsonApiOptions = {
    include: ["author", "comments"],
    fields: {
      articles: ["title", "body", "createdAt"],
      people: ["name"],
    },
    filter: { status: "published" },
    sort: ["-createdAt"],
    page: { number: page, size: 10 },
  };

  const url = buildJsonApiUrl("articles", options);

  return useQuery({
    queryKey: ["articles", options],
    queryFn: () => jsonApiFetch(url, ArticleListResponse),
    //                               ^ schema goes here
  });
}
```

Now `data` is fully typed *and* runtime validated. If the server returns something unexpected — a missing field, a wrong type, an unexpected `null` — Valibot throws before the data ever reaches your component.

**The layer cake looks like this:**

```
Component
  └── useArticles(page)
        └── React Query (caching, keys from JSON:API contract)
              └── jsonApiFetch(url, schema)
                    ├── fetch() with JSON:API headers
                    ├── error path → validate against JsonApiErrorResponse
                    └── success path → validate against ArticleListResponse
                          ├── base structure (data, included, links, meta)
                          └── attributes (title: string, createdAt: isoTimestamp, ...)
```

The nice thing is the base JSON:API schemas almost never change — that *is* the stable contract. Your resource-specific attribute schemas evolve with your API, and Valibot catches any drift between what the server actually returns and what your frontend expects. That's the kind of bug that's otherwise invisible until something breaks in a component three layers up.

---

## Real value can json:api specification adoption bring to evolving project for stakeholders

Honestly, it comes down to three things that stakeholders actually care about:

**1. It makes the system cheaper to run as you grow.**

The compound documents feature (fetching related data in one request instead of many) directly reduces the number of API calls your infrastructure has to serve. Fewer calls = fewer containers spinning, less database load, less egress. This isn't theoretical — it's arithmetic. A view that makes 20 requests today makes 1 tomorrow. Multiply that by your user base. The savings are proportional to scale, which is exactly when a SaaS company starts caring about infrastructure cost.

**2. It makes engineers faster at building new things.**

Without a standard, every new feature involves a mini-negotiation between frontend and backend about how the API should look. With JSON:API, that conversation is already settled. The backend declares a resource, the frontend consumes it through a generic layer. No adapter code, no custom types, no "how does this endpoint work again." This compounds — the 50th endpoint is as easy to build as the 5th, which is not true today.

**3. It reduces the surface area for bugs during and after the merge.**

Two products merging into one means two sets of API conventions colliding. Every inconsistency is a potential bug — a field named differently, an error shaped differently, pagination working differently. A shared contract eliminates that entire class of problems. Runtime validation (Valibot) catches the rest before they reach users. For stakeholders, this translates to fewer incidents, less QA time, and more predictable release cycles.

That's really it. Everything else — the spec details, the cache key topology, the Valibot schemas — is implementation. The business case is: lower infrastructure costs, faster feature delivery, fewer bugs. All three get more pronounced as the product and team grow, which is presumably the plan.

The one thing I'd flag honestly: the value is back-loaded. Phase 0–1 is investment with limited visible return. The payoff arrives in Phase 2+ when the patterns are established and every new piece of work is faster and cheaper than it would have been otherwise. Stakeholders should expect a J-curve, not immediate savings.