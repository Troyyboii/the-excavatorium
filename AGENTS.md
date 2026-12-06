<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Imported from Codex memory (2026-11)

- Preserve fail-closed provider boundaries; do not loosen held/unknown provider-usage reconciliation.
- Run `bun run mcp:manifest` before frontend tests.
- The build can rewrite `src/routeTree.gen.ts` line endings; do not treat that diff as an intentional change.
- Custodian unknown-usage reconciliation fields (`owner_acknowledged_unknown_at`, `custodian_acknowledge_unknown_provider_reservation`) are load-bearing — check usages before renaming or removing them.
