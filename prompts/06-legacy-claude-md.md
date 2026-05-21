Create a `CLAUDE.md` in the project root with the stack and
conventions of this codebase. What goes in here is what a new
developer (human or AI) needs to know first in order to work
productively.

Identify concretely:
- .NET version (from `.csproj` `TargetFramework`)
- Web framework: MVC / Web API / Blazor / mix
- ORM choice(s) and how they are used (writes vs reads)
- DI container
- Auth / identity layer
- Background jobs and tasking
- Test stack
- Frontend build stack (if present)

Also describe:
- Deviations between modules where the convention isn't uniform
- Naming conventions for classes, controllers, processors
- How a feature typically flows from controller → DB

No domain glossary here — technical context only.
Max 200 lines.
