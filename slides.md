# 2025

### A fundamental shift

---

## The architecture

- **Headless** — backend and frontend fully decoupled
- **FastAPI** (Python) as the API layer — async, OpenAPI for free
- **Next.js + Tailwind** as a separate front-end
- **Postgres** for data, **Alembic** for migrations
- **JWT** for authentication
- **Docker Compose** — everything on every laptop with one command

<span class="lead">Deliberately the modern web stack of 2026. The same thing you find in every greenfield app today.</span>

Notes:
For Innovine's .NET folks: this is "what the other side of the world does".
Headless = SPA + API. Same pattern as Blazor WebAssembly + Web API,
or Angular + ASP.NET. The choices aren't exotic, just a different colour.

---

## First: Claude Design

Anthropic's visual design tool. Iterate on colour, typography and
components before a single line of code is written.

```
   Claude Design  ←  "design for a corporate quote tool,
       │             calm, compact, one accent colour"
       ▼
   DESIGN.md (palette · typography · spacing · components)
       │
       ▼
   Claude Code (build)  →  consistent UI from commit 1
```

<span class="lead">Skip this step and you get the default shadcn look. With `DESIGN.md` as context, the generated UI respects your design choices.</span>

Notes:
Demo flow: open Claude Design, type a short brief, iterate a few
times on variants, pick one, export as `DESIGN.md`. Switch to
Claude Code, drop `DESIGN.md` in the project root, paste the start prompt.
The start prompt explicitly says "respect DESIGN.md" — Claude Code
then picks up the tokens.

---

## The start prompt

```markdown
Build a "Quote Tool" application. Dockerized with
docker-compose: postgres, fastapi, nextjs as separate services.

Respect `DESIGN.md` for all visual choices.

## Back-end: FastAPI

### Architecture
- SOLID principles
- Strict 1 file, 1 class — no exceptions, not even for schemas
- Layered structure: controllers (routers) → services → repositories
- Services have a factory function that produces the instance,
  used by FastAPI's Depends() for dependency injection

### Database & models
- SQLAlchemy async models, 1 model per file
- Alembic for database migrations
- Async database sessions

### Schemas & validation
- Pydantic schemas: separate request and response schemas, 1 per file
- Config via pydantic-settings with .env
- Type hints everywhere, no Any

### Security & infra
- Authentication via JWT tokens, all endpoints protected
- Role-based access: sales / manager
- Custom exception classes + exception handlers
- CORS middleware for the standalone frontend

### Domain logic (services)
- Quote-number generator: year + incrementing (2026-0001)
- Total calculation: lines → subtotal → discount → VAT → total
- Status workflow: draft → sent → accepted | rejected
  (no jumps; rejection is also possible after sent)

## Front-end: Next.js (latest)
- Login screen
- Dashboard with quotes, filterable by status
- Customers CRUD
- Products catalogue CRUD
- Quote editor: pick customer, add lines,
  live totals (subtotal / discount / VAT / total)
- Status actions: send, accept, reject
- Duplicate quote
- Responsive design

## Entities
- User: email, hashed_password, name, role
- Customer: company_name, contact_person, email, phone, address
- Product: name, description, unit_price, vat_rate
- Quote: number, customer_id, user_id, date, expiration_date,
  status, discount_pct, note
- QuoteLine: quote_id, product_id, quantity,
  unit_price_snapshot, discount_pct

## Seed data
- 2 test users: sales@test.com / manager@test.com (password)
- 6 customers, varied across sectors
- 15 products with realistic prices
- 5 sample quotes spread across all statuses
```

---

## Architecture made explicit — generate ADRs

```markdown
Generate Architecture Decision Records for the
quote tool we just delivered. Only for what is
actually in the code — no wishlist.

Format: one ADR per decision, in
`docs/adr/NNNN-title.md`. Per ADR:
- Context · which problem, which tension
- Decision · what was chosen
- Consequences · what it gives + what it costs
- Alternatives considered · what was rejected, why

Start with the most impactful choices:
- Layered structure (controllers → services → repositories)
- Strict 1 file / 1 class
- Async SQLAlchemy + Alembic
- JWT auth + role-based authorization
- Separate request and response schemas
- Custom exception classes + handlers

Maximum 25 lines per ADR. Concise, no marketing language.
```

Notes:
ADRs make explicit the architecture that was implicit in the prompt.
Important that we limit Claude to what it really built — otherwise
you get hallucinated decisions. This forms the natural bridge to
SOLID: "these ADRs lean on the following principles…".

---

## S — Single Responsibility

> A class does one thing — nothing more.

<div class="columns">
<div>

<span class="bad">Python — Not</span>

```python
class QuoteService:
    def create(...): ...
    def calculate_total(...): ...
    def send_email(...): ...
    def generate_pdf(...): ...
    def save(...): ...
# five hats in one class
```

</div>
<div>

<span class="good">Python — Yes</span>

```python
class QuoteService:
    def create(self, data): ...

class TotalCalculator:
    def calculate(self, q): ...

class QuoteMailer:
    def send(self, q): ...

class QuotePdfGenerator:
    def generate(self, q): ...

class QuoteRepository:
    def save(self, q): ...
```

</div>
<div>

<span class="bad">C# — Not</span>

```csharp
public class QuoteService
{
    public Quote Create(...) { ... }
    public decimal CalculateTotal(...) { ... }
    public void SendEmail(...) { ... }
    public byte[] GeneratePdf(...) { ... }
    public void Save(...) { ... }
}
// five hats in one class
```

</div>
<div>

<span class="good">C# — Yes</span>

```csharp
public class QuoteService { public Quote Create(...) { ... } }
public class TotalCalculator { public decimal Calculate(Quote q) { ... } }
public class QuoteMailer { public void Send(Quote q) { ... } }
public class QuotePdfGenerator { public byte[] Generate(Quote q) { ... } }
public class QuoteRepository { public void Save(Quote q) { ... } }
```

</div>
</div>

---

## O — Open / Closed

> Adding is fine. Leave existing code alone.

<div class="columns">
<div>

<span class="bad">Python — Not</span>

```python
def calculate_discount(line, type_):
    if type_ == "percentage":
        return line.subtotal * line.pct
    elif type_ == "fixed_amount":
        return line.discount_amount
    elif type_ == "tiered":
        ...
# new variant
# = existing function opened up
```

</div>
<div>

<span class="good">Python — Yes</span>

```python
class DiscountStrategy(Protocol):
    def calculate(self, l) -> Decimal: ...

class Percentage(DiscountStrategy):
    def calculate(self, l) -> Decimal:
        return l.subtotal * self.pct

class Tiered(DiscountStrategy):
    def calculate(self, l) -> Decimal:
        ...
# new file, old stays green
```

</div>
<div>

<span class="bad">C# — Not</span>

```csharp
public decimal CalculateDiscount(
    Line l, string type_)
{
    if (type_ == "percentage")
        return l.Subtotal * l.Pct;
    else if (type_ == "fixed_amount")
        return l.DiscountAmount;
    else if (type_ == "tiered")
        return ...;
    // new variant
    // = method opened up again
}
```

</div>
<div>

<span class="good">C# — Yes</span>

```csharp
public interface IDiscountStrategy
{
    decimal Calculate(Line l);
}

public class Percentage : IDiscountStrategy
{
    public decimal Calculate(Line l)
        => l.Subtotal * Pct;
}

public class Tiered : IDiscountStrategy { ... }
// new file, old stays green
```

</div>
</div>

---

## L — Liskov Substitution

> A replacement behaves exactly like the original.

<div class="columns">
<div>

<span class="bad">Python — Not</span>

```python
class Tiered(DiscountStrategy):
    def calculate(self, line):
        if line.quantity < self.threshold:
            return None
            # ← contract broken
        return line.quantity * \
               line.price * self.pct
```

</div>
<div>

<span class="good">Python — Yes</span>

```python
class Tiered(DiscountStrategy):
    def calculate(self, line) -> Decimal:
        if line.quantity < self.threshold:
            return Decimal("0")
            # ← contract honoured
        return line.quantity * \
               line.price * self.pct
```

</div>
<div>

<span class="bad">C# — Not</span>

```csharp
public class Tiered : IDiscountStrategy
{
    public decimal? Calculate(Line l)
    {
        if (l.Quantity < Threshold)
            return null;
            // ← contract broken
        return l.Quantity * l.Price * Pct;
    }
}
```

</div>
<div>

<span class="good">C# — Yes</span>

```csharp
public class Tiered : IDiscountStrategy
{
    public decimal Calculate(Line l)
    {
        if (l.Quantity < Threshold)
            return 0m;
            // ← contract honoured
        return l.Quantity * l.Price * Pct;
    }
}
```

</div>
</div>

---

## I — Interface Segregation

> Keep an interface small. Not one list of everything for everyone.

<div class="columns">
<div>

<span class="bad">Python — Not</span>

```python
class DiscountService(Protocol):
    def calculate(self, l) -> Decimal: ...
    def serialize(self) -> dict: ...
    def audit(self) -> str: ...
    def export_pdf(self) -> bytes: ...
    def email_customer(self) -> None: ...
# five hats in one interface
```

</div>
<div>

<span class="good">Python — Yes</span>

```python
class DiscountStrategy(Protocol):
    def calculate(self, l) -> Decimal: ...

# audit, serialize, pdf, email
# belong in other interfaces,
# each with its own responsibility
```

</div>
<div>

<span class="bad">C# — Not</span>

```csharp
public interface IDiscountService
{
    decimal Calculate(Line l);
    Dictionary<string, object> Serialize();
    string Audit();
    byte[] ExportPdf();
    void EmailCustomer();
}
// five hats in one interface
```

</div>
<div>

<span class="good">C# — Yes</span>

```csharp
public interface IDiscountStrategy
{
    decimal Calculate(Line l);
}

// IAudit, ISerializable, IPdfExporter,
// IEmailSender — each narrow and its own.
```

</div>
</div>

---

## D — Dependency Inversion

> Ask for "something that can do X", not for "this specific X".

<div class="columns">
<div>

<span class="bad">Python — Not</span>

```python
class QuoteService:
    def __init__(self):
        self.discount = Percentage(0.10)
        self.db = PostgresRepo()
# hard-wired
# no test without a real DB
```

</div>
<div>

<span class="good">Python — Yes</span>

```python
class QuoteService:
    def __init__(
        self,
        discount: DiscountStrategy,
        repo: QuoteRepository,
    ):
        self.discount = discount
        self.repo = repo
# swappable via Depends()
```

</div>
<div>

<span class="bad">C# — Not</span>

```csharp
public class QuoteService
{
    private readonly Percentage _discount
        = new(0.10m);
    private readonly PostgresRepo _db
        = new();
}
// hard-wired,
// no test without a real DB
```

</div>
<div>

<span class="good">C# — Yes</span>

```csharp
public class QuoteService
{
    public QuoteService(
        IDiscountStrategy discount,
        IQuoteRepository repo)
    {
        _discount = discount;
        _repo = repo;
    }
}
// swappable via DI container
```

</div>
</div>

---

## The modification

```markdown
Add "Tiered discount". Work red → green,
and apply Open/Closed along the way.

## Step 1 — Refactor toward OCP
- Replace the if/elif on discount type with a
  `DiscountStrategy` Protocol with implementations
  per existing variant (Percentage, FixedAmount)
- Per variant, first write a test that captures
  the current outcome
- pytest → red, refactor, pytest → green
- Don't change any other behaviour

## Step 2 — Add Tiered
- `Tiered(threshold: int, percentage: Decimal)`
- Above threshold: quantity × price × percentage
- Test first: threshold=10, pct=5%, quantity=12 → 60.00
- pytest → red, implement, pytest → green
- Edge cases: exact threshold, quantity below

## Step 3 — Wire via DI
- Register the strategies so QuoteService can pull
  them via Depends()
- Don't touch other endpoints

## Step 4 — End-to-end with Playwright
- Generate a Playwright test in `e2e/tiered-discount.spec.ts`
- Login → new quote → pick Tiered (threshold=10, pct=5%)
  → add line with quantity=12 → assert that the UI shows
  €60.00 discount, total adds up, status stays "draft"
- Run `npx playwright test` — make it green
- Edge case: same flow with quantity=9 → discount €0.00
```

Notes:
Steps 1-3 cover the domain logic red/green. Step 4 is the e2e — shows
the whole stack (frontend → API → DB → frontend) behaves. Cool kicker:
Claude generates the browser driver, fixtures and assertions in one
prompt. While it runs you see red → green scroll through the terminal,
plus the browser driving itself if you add `--headed`.

---

# Now your world

### Same idea, .NET

<span class="lead">From here you steer along. Suggestions, alternatives, "no, we do it this way" — all welcome.</span>

Notes:
Bridge slide. Short intro: we're building the same quote tool again,
now in their stack. From here it's collaborative — audience proposes
features and conventions, I drive Claude.

---

## The .NET stack

- **.NET 10** + **ASP.NET Core MVC** (no Web API + SPA)
- **ASP.NET Core Identity** with **Guid** keys, local
- **EF Core** + **SQL Server** — both in containers
- **FluentValidation**, **Microsoft DI**
- **Frontend for the demo:** MVC views + Bootstrap 5 via CDN
  *(in production: Vite + jQuery + Bootstrap + Sass)*

<span class="lead">The in-house .NET conventions (`AGENTS.md`) one-to-one — only dev and runtime are dockerized instead of running on local Windows. Hangs in the polysynergy stack via Traefik.</span>

Notes:
Short explanation that the architecture stays identical (controllers →
processors → commands/queries), but dev/runtime environment differs.
No local .NET install; everything in containers, routed via Traefik
on `quote-net.demo.home`.

---

## The .NET start prompt

```markdown
Build a "Quote Tool" following the in-house .NET conventions
(reference: AGENTS.md from the reference solution).

Deliberate deviation: dev and runtime fully dockerized on Linux.
Architecture one-to-one as in AGENTS.md. Respect DESIGN.md.

## Solution structure
- QuoteTool.UI — MVC web app
- QuoteTool.UI.Core — processors, commands, queries, EF, validators
- QuoteTool.UI.Domain — interfaces, models, constants

## Stack
- .NET 10, ASP.NET Core MVC
- ASP.NET Core Identity (Guid keys, local)
- EF Core + SQL Server (containers)
- Demo frontend: MVC + Bootstrap 5 via CDN

## Dockerization
- Multi-stage Dockerfile: sdk:10.0 → aspnet:10.0
- docker-compose.yml: app + db (mssql/server:2022-latest)
- App on host-traefik network
- Route Host(`quote-net.demo.home`), entrypoint web, port 8080
- Connection string via env: ConnectionStrings__DefaultConnection

## Architecture (layered, CQRS-lite)
- Controller → Processor → Command/Query → DB
- Thin controllers; processors hold use-case logic, no DbContext
- Commands for writes, Queries for reads (CQRS-lite)
- Microsoft DI with naming I{ClassName} ↔ {ClassName}
- Domain assembly holds interfaces, Core the implementations

## Validation & mutations
- FluentValidation, AbstractValidator<T>
- Mutations return ValidatedResult<T>
- SaveAsync()/Save() extensions set the audit fields

## Domain logic (processors)
- Quote-number generator: year + incrementing (2026-0001)
- Total calculation: lines → subtotal → discount → VAT → total
- Status workflow: draft → sent → accepted | rejected
- Discount strategies: Strategy pattern, IDiscountStrategy in
  Domain, implementations in Core, via DI

## Entities
- ApplicationUser : IdentityUser<Guid> — name, role
- Customer: company_name, contact_person, email, phone, address
- Product: name, description, unit_price, vat_rate
- Quote: number, customer_id, user_id, date, expiration_date,
  status, discount_pct, note
- QuoteLine: quote_id, product_id, quantity,
  unit_price_snapshot, discount_pct

## Seed (idempotent)
- 2 test users via IdentitySeeder with permissions
- 6 customers, 15 products, 5 sample quotes spread across statuses

## Run
- docker compose up -d
- Reachable at http://quote-net.demo.home via Tailscale
- docker compose exec app dotnet ef database update for migrations
```

Notes:
Full prompt is also in `slides/prompts/04-dotnet-startprompt.md`
for copy-paste. Afterwards same flow as Python: generate ADRs,
red/green on the domain logic via xUnit, then a modification where
the audience thinks along.

---

## But in the real world: legacy

Greenfield is deceptively easy. Modifying an existing system
is a different beast — and in a large, messy codebase it gets
heavier, not impossible.

**What helps:**
- **Initiation:** let Claude first absorb the codebase —
  systematic prompts to map stack, layers and domain
- **Documentation as context:** ADRs, AGENT-HANDOFFs,
  "how we do it"-text — Claude reads along
- **Keep it small:** not "refactor this module", but "split this
  one function"; one change at a time
- **Tests first, even if there are none yet:** write a regression
  test before you touch anything

<span class="lead">Greenfield = "may I?". Legacy = "may I do it the way we already do it?". More preparation, but the biggest time savings sit here.</span>

Notes:
Reality check before the legacy demo. Greenfield (Python + .NET)
shows what's possible; in their day-to-day everything is legacy.
Twitter pretends it goes smoothly everywhere — in a 10-year-old
.NET monolith it doesn't. It still works, human discipline goes
up. Initiation + documentation are the lever — and we're about
to make that concrete on a real legacy app.

---

## Strategic ambiguity

Deliberately do *not* nail everything down in your prompt.

- No file paths, no template, no "do it like this"
- Claude has to read the codebase itself to find the right spot
- What it finds and what it misses = your signal: which context
  is still missing in `CLAUDE.md` / `ARCHITECTURE.md` / `GLOSSARY.md`?

<span class="lead">Counter-intuitive: the more ambitious your legacy, the less you put in the prompt. The ambiguity does the work.</span>

Notes:
Important meta-technique. Works for greenfield too (Claude invents
nice defaults), but in legacy it's crucial — if you nail everything
down you miss the signal that your context files are incomplete.
Example: "add a filter to the statuses endpoint" — if Claude doesn't
know which controller, that module knowledge is missing from CLAUDE.md.
That's not failure, that's feedback.

---

## Mapping the legacy app

Five prompts, each a different artifact:

| # | Goal | Output |
|---|---|---|
| 1 | Surface map of the solution | `ARCHITECTURE.md` |
| 2 | Stack & conventions | `CLAUDE.md` |
| 3 | Domain glossary | `GLOSSARY.md` |
| 4 | Health & known issues | `STATUS.md` |
| 5 | Onboarding path | `ONBOARDING.md` |

<span class="lead">1 and 2 live: audience watches Claude exploring. 3-5 pre-generated: we read the output. After that, optionally a real change based on what we now know.</span>

Notes:
Switch to terminal/IDE with a fresh Claude session in the legacy
project root. Prompt 1 is ready in
`slides/prompts/05-legacy-architecture.md`. Live: paste, wait ~5 min,
scroll through the output, discuss what it did and didn't find. Then
prompt 2 (`06-legacy-claude-md.md`). After that, back to slides, show
pre-generated results from 3-5. Optionally close with prompt 10
(parameter-cache bug) as a bonus — "now that we have these documents,
a feature prompt would look like this".

---

## AI accelerates — SOLID keeps grip

With AI you generate in an hour what used to take weeks.
Fantastic. And a trap.

- Volume without structure becomes debt — faster than ever
- Growing a class from 200 lines to 2000 used to be a year's work;
  now it's an afternoon

SOLID is then the brake. Not as holy doctrine, but as a daily
check: *should this be one class, or five? May I add this, or
do I split first?*

<span class="lead">The discipline isn't typing differently. It's stopping at the right moments and choosing between opening up one file or adding a new one.</span>

Notes:
Land this on principle, not aimed at the audience's chair. Don't
point at "you all have x". The point is universal: AI accelerates
everything — including how fast sprawl grows. SOLID becomes more
important, not less. Concrete Monday tip: with every change you let
AI make, ask yourself "is this still one responsibility?" — if not,
split first before continuing.

---

## What we learned

After the mapping:

- We have artifacts: a follow-up developer (human or agent) can
  start tomorrow
- Strategic ambiguity revealed where our `CLAUDE.md` has gaps
- A feature prompt based on this finds the right layers without
  us having to dictate paths

<span class="lead">This is how you make legacy AI-ready — not through one big-bang refactor, but by building context before you touch anything.</span>

Notes:
Closing block of the legacy demo. Bridge to the dev setup: everything
we just did runs on the same stack as the greenfield demos. Same Claude
Code, same mental model — different context files.
The five mapping prompts are also in `slides/prompts/` so attendees
can unleash them on their own codebases on Monday.

---

# How I work

### The environment behind this training

<span class="lead">Not as a prescription. As an illustration of what an AI-mature setup can look like.</span>

Notes:
Bridge to the dev-setup section. Short intro: we've just built two
greenfields. Now a quick tour of the environment that hosts that —
including this entire training itself.

---

## polysynergy

```
24/7 home server — Ubuntu 26.04, Ryzen 9, 64GB RAM, 2TB NVMe
Tailscale-only (no internet exposure)

  ├─ Traefik    ← reverse proxy, *.home routing
  ├─ Docker     ← every project in its own compose stack
  ├─ dnsmasq    ← split-DNS for *.home inside the tailnet
  └─ apcupsd    ← UPS, graceful shutdown on power loss
```

<span class="lead">IDE on Mac, execution on the server. Works anywhere Tailscale is — Mac, iPhone, on-site with you right now.</span>

Notes:
The server lives at home in Veldhoven. I work from the Mac via Tailscale,
see the server as if it were next to me. No ports open to the internet
— everything via VPN. Every project (including these training slides)
hangs behind Traefik at `<project>.<customer>.home`.

---

## tmux per project

```bash
$ psp innovine trainingen
   ↓
   tmux 'innovine-trainingen', two panes:
     ┌────────────────────┬─────────────────┐
     │  Claude Code       │  free shell     │
     │  (interactive      │  (build, git,   │
     │   agent)           │   logs, ...)    │
     └────────────────────┴─────────────────┘
```

- Session keeps running when I SSH-disconnect
- One Claude per project, persistent — conversations a few days old
- `psls` shows everything that's running

Notes:
Here's the trick of persistent agents: they don't live in my IDE tab,
they live in tmux on the server. Disconnect my Mac, fall asleep,
next day I attach again and Claude sits exactly where I left it.

---

## CLAUDE.md — stacked rules

```
~/.claude/CLAUDE.md          ← working style, brain access, lang=NL
   ↓
~/CLAUDE.md                   ← server host context (polysynergy)
   ↓
~/projects/<customer>/<project>/CLAUDE.md   ← stack, conventions, deploy
   ↓
~/projects/<customer>/<project>/<module>/CLAUDE.md   ← exceptions
```

<span class="lead">Each layer adds — lower-level overrides more specifically. What the agent knows about your project lives here, not in its head.</span>

Notes:
This is the lever. One good CLAUDE.md per project = the Claude knows
more than a new colleague on day 3. Same goes for the host agent:
server-level CLAUDE.md has all the infra context. For you: one file
at the repo root, first investment, long-term payoff.

---

## ~/brain — second brain

<div class="columns">
<div>

```
~/brain/
├── Klanten/<customer>/
│   └── projecten/<project>/
│       ├── decisions.md
│       ├── snags.md
│       └── sessions/
├── Daily/    ← host agent
├── Weekly/   ← host agent
├── Inbox/quick/
└── Personal/  (chmod 700)
```

</div>
<div>

- Plain markdown, Obsidian on Mac/iPhone
- Git auto-sync every 10 min to a bare repo
- **Three writers:** me (in Obsidian), the host agent, project Claudes
- **Path discipline:** project Claude stays in its own customer folder
- `Personal/` off-limits for agents

</div>
</div>

<span class="lead">Classic "second brain" (Obsidian vault), but shared with the agents. CLAUDE.md = rules. Brain = knowledge and history. Two different things, two different places.</span>

Notes:
The "second brain" concept (Tiago Forte) — external notes as a memory
extension. With me it's not just my second brain, it's also the agents'
second brain. During this project the Claude building these slides has
already left a few entries — e.g. a snag about the Traefik label
constraint that would have saved me time yesterday if I'd known it
earlier.

---

## This training was built here

By the same Claude you've watched in action today.
The session is still open in a tmux on polysynergy.

```bash
$ tmux attach -t innovine-trainingen
```

<span class="lead">Ask whatever you want — how a prompt was structured, why a choice was made, how long a block took. It's all in the transcript.</span>

Notes:
The meta twist. Demo option: live-attach to tmux, audience sees the
scrollback with all prompts and my replies. Show a few of today's
course-corrections ("no, this is shockingly bad", "scrap everything",
etc.) — no sales pitch, just the real working mode where AI tools
are colleagues you have to actively steer.

---

## Thanks

**Take home for Monday:**
- One `CLAUDE.md` in your main repo
- One red→green flow on a real feature
- Plan mode on for non-trivial work

<br>

Reach me any time at `dion@polysynergy.com` if you want to spar.

<span class="lead">Floor is yours.</span>

Notes:
Don't close on a statement — leave 5-10 minutes for the audience.
Three Monday actions are small enough to actually do; four or five
becomes a list nobody opens.
