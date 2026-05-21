Create a `STATUS.md` that documents what runs and what doesn't.

Combine:
- `docker-compose.yml` and any `.env` / startup scripts
- `AGENT-HANDOFF.md` or comparable handoff documents
- README, `TODO` / `FIXME` comments in the code, `[Obsolete]` attributes

For each service or module:
- Status: works / restart-loop / not tested / unknown
- Known issues or workarounds
- How to start it locally (if it differs from the standard
  compose flow)

End with "Open questions for a new developer" — at least three
concrete things the codebase itself doesn't answer.

Max 150 lines.
