# The plan file

`REPO/.topdown/plan.json`. You write this; the builder adds the files, functions, code and line numbers from the source.

## Example

```json
{
 "title": "Corner shop",
 "about": "Online shop with a web front end and three services.",
 "parts": [
  {"id": "browser", "name": "Browser", "kind": "user", "group": "Way in", "role": "Where the shopper is."},
  {"id": "lb", "name": "Load balancer", "sub": "public", "kind": "gate", "group": "Way in",
   "role": "Shares requests between the web copies.", "dir": "k8s/ingress.yaml"},
  {"id": "web", "name": "Web app", "kind": "service", "group": "App", "role": "Shows pages and calls the services.",
   "src": ["services/web"],
   "run": {"copies": 3, "cpu": 0.5, "gb": 1, "gpu": 0, "from": "k8s/web.yaml:14"}},
  {"id": "orders", "name": "Orders", "kind": "service", "group": "App", "role": "Takes orders and charges cards.",
   "src": ["services/orders"],
   "floors": {"checkout": ["services/orders/checkout", "services/orders/cart.py"]}},
  {"id": "db", "name": "Postgres", "kind": "data", "group": "Data", "role": "Orders and customers.", "tables": true, "managed": true},
  {"id": "stripe", "name": "Stripe", "kind": "outside", "role": "Charges cards."}
 ],
 "links": ["web>orders", "orders>db"],
 "journeys": [
  {"name": "Pay for an order", "steps": [
   {"does": "Presses pay", "request": "POST /checkout",
    "path": "browser lb web orders stripe | orders db",
    "runs": ["services/web/routes.py#checkout", "services/orders/checkout/pay.py#pay",
             "services/orders/checkout/pay.py#Card.charge", "db:orders"]}
  ]}
 ],
 "notes": ["Machine sizes come from the production overlay."]
}
```

## Parts

| Field | Meaning |
|---|---|
| `id` | Short and unique: letters, digits, `_`, `-` |
| `name` | Normal capitals ("API gateway"). The page puts labels in capitals itself. Up to about 20 characters reads best |
| `sub` | Optional second word when two parts share a name, such as `public` and `internal` load balancers |
| `kind` | `service` (building with code), `data` (tank: database, cache, queue, storage), `gate` (load balancer or proxy), `outside` (someone else's service, or the model provider), `user` (browser, phone, terminal) |
| `group` | District name. Parts in a group are placed together. 2 to 5 groups works best. Leave it out for `outside` |
| `role` | One plain sentence |
| `src` | Folders or files, from the repo root. The most specific part wins, so a part can hold a folder while another holds one inside it |
| `dir` | What to show as "Code" when there is no `src`, such as a config file |
| `run` | `copies`, `cpu` (per copy, fractions allowed), `gb`, `gpu`, and `from` (file:line). With autoscaling also `max` and `scale` (file:line of the autoscaler). Leave it out if the repo doesn't say |
| `match` | Optional, for `data` and `outside`: a pattern that shows the code using it, when its name alone isn't in the code, such as `"boto3|s3_client"` |
| `managed` | `true` when a cloud provider runs it, so missing sizes are expected |
| `floors` | Optional. Rename or regroup floors: `{"floor name": ["folder or file", ...]}`. Without it, floors are the first level of subfolders |
| `tables` | For `data`: `true` to show the tables found in SQL, Prisma, Django, SQLAlchemy, SQLModel, TypeORM or Rails files, or a list of folders to take them from |
| `inside` | For `data`, by hand: `{"group": {"table or topic": ["column", ...]}}`. Good for queues, caches and buckets |
| `at` | Optional `[column, row]` to pin a part. Normally leave it out; the builder finds a layout |

## Links

`"a>b"` means a calls b. Links used by a journey are added for you, so list only the others.

The builder looks for proof of each link by itself. For one it can't find, open the code and add the place:

```json
"proof": {"orders>db": "services/orders/store.py:41",
          "orders>stripe": "services/orders/pay.py:88 client.charge("}
```

The place is checked. Within five lines of it, the file has to name one of the two sides. When the code uses other words, add them after the line number, as in the second one. A place that doesn't show the connection is ignored, and the link stays dashed.

## Journeys

A journey is `name` plus `steps`. Each step:

| Field | Meaning |
|---|---|
| `does` | What the person does or sees: "Presses pay", "Waits for the email" |
| `request` | `POST /checkout`, `job: send_receipt`, `make deploy`. Optional |
| `path` | Part ids in the order the request visits them. `\|` starts another branch: `"web orders db \| orders stripe"` means web calls orders, orders calls db, then orders calls stripe |
| `runs` | Functions in the order they run, across all parts: `path/to/file.py#name` or `path/to/file.py#Class.name`. The path can be shortened from the left while it stays unique. A request handler written inline is named by its route: `server.ts#POST /api/items`. For tables use `partid:table` |
| `start` | In place of `runs`: the entry function. The builder follows the calls automatically |

Background work is its own step, starting from the queue: `"path": "queue worker db"`.

## Wiring

Optional. The wiring view is read from the deployment files on every build; this block only corrects or completes it.

```json
"wiring": {
  "use": ["deploy/production"],
  "first": "AWS ECS Fargate",
  "skip": ["Docker Compose"],
  "names": {"ai-gw-prod": "AI gateway"},
  "same": {"ai-gw-prod": "gateway"},
  "add": [{
    "name": "AWS ECS Fargate", "where": "infra/lib", "word": "task",
    "boxes": [
      {"name": "Load balancer", "kind": "gate", "from": "infra/lib/web.ts:22"},
      {"name": "backend", "run": {"copies": 2, "cpu": 2, "gb": 4, "from": "infra/lib/web.ts:40"}},
      {"name": "AI gateway", "run": {"copies": 4, "max": 10, "cpu": 2, "gb": 8, "from": "infra/lib/gateway.ts:18", "scale": "infra/lib/gateway.ts:31"}},
      {"name": "Postgres", "kind": "data", "size": "db.r6g.large", "from": "infra/lib/db.ts:9"}
    ],
    "wires": {
      "Load balancer>backend": {"from": "infra/lib/web.ts:52", "say": "HTTPS 443 → 8000", "kind": "route"},
      "backend>AI gateway": "backend/llm.py:12",
      "backend>Postgres": {"from": "backend/db.py:7", "say": "Postgres 5432"}
    }
  }]
}
```

| Field | Meaning |
|---|---|
| `use` | Folders to read first, for a repo with several variants. Also lets in folders that are normally skipped, such as `extras` or `overlays` |
| `first` | Which way of deploying to show first, by the name the build prints |
| `skip` | Ways of deploying to leave out |
| `names` | Nicer names for boxes |
| `same` | Which building a box runs, as box name to part `id`, when the build matched it to the wrong one or to none |
| `add` | Boxes and wires you read yourself. With the `name` of one that was already found, they are added to it; otherwise a new one is made. `word` is what one copy is called: task, pod, container, machine |

A box has `name`, `kind` (service, data, gate, outside or user; service if left out), and `run` or `size`. A wire is `"a>b"` with the file and line that shows it, or an object with `from`, and optionally `say` (protocol and port), `via` (what shares requests out) and `kind`: `route` through a load balancer, `address` for a setting or call (the default), `queue` for messages.

Put `"open": "wiring"` at the top level of the plan to open the page on the wiring instead of the city.
