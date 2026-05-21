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
