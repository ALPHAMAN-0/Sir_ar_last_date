# C4 model: the architecture in four zoom levels

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels,
like Google Maps. Each level answers a different question, and each page below is one level.
The diagrams here are the single source: [arc42](../02-arc42/README.md) links to them instead of
copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its user and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The page, the Worker and the data store, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the page and inside the Worker | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component. Not drawn for this project. | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run: developer machine, build, Cloudflare, teacher's browser | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Dark blue is a person, blue is the system, light blue is a component, grey is an external system.
Containers are things that run or store data on their own, such as the page, the Worker and the
browser's local storage. A C4 container is not the same as a Docker container.

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. Names are the same on every page, in arc42, in the ADRs and in the RTM. The names are listed in
   [the level 2 page](02-container.md).
6. Only what exists. Every element and arrow is backed by code or configuration. An arrow that
   is platform behaviour (for example the browser runs the bundle) is marked `(inferred)`.

## Names used on every page

| Name | Type | Where it lives |
|------|------|----------------|
| Teacher | Person | Uses the page in a browser |
| Final Destination | Software system | The whole app: the page and the Worker |
| Page | Container | The React single-page app, in the teacher's browser |
| Browser Storage | Data store container | Browser `localStorage`, one key |
| Worker API | Container | The Cloudflare Worker that serves `/api/v1/` |
| GitHub API | External system | `api.github.com`, REST and GraphQL |
| Cloudflare Edge Cache | External system | Workers Cache, in front of the Worker |
| SheetJS CDN | External system | Vendor host of the `xlsx` package, used at install time |
| State Store, Sheet Reader, Judgement Logic, Similarity Checks, API Client, Screens | Components of the Page | See [level 3](03-component.md) |
| Router, GitHub Client, Route Handlers, Shared Contract | Components of the Worker API | See [level 3](03-component.md) |

## Level pages

- [01-system-context.md](01-system-context.md): Level 1, the system context.
- [02-container.md](02-container.md): Level 2, the containers.
- [03-component.md](03-component.md): Level 3, the components of the Page and of the Worker API.
- [04-code.md](04-code.md): Level 4, not drawn, with the reason.
- [05-deployment.md](05-deployment.md): the deployment view.

**Evidence:** `README.md`, `wrangler.jsonc`, `package.json`, `src/`, `worker/`, `shared/`
