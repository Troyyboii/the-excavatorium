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
- Run `bun run mcp:manifest:check` before frontend tests. On Windows, `bun run mcp:manifest` produces a large false diff from a Zod version skew; do not commit it.
- The build can rewrite `src/routeTree.gen.ts` line endings; do not treat that diff as an intentional change.
- Custodian unknown-usage reconciliation fields (`owner_acknowledged_unknown_at`, `custodian_acknowledge_unknown_provider_reservation`) are load-bearing — check usages before renaming or removing them.

## Local environment (Windows)

- Database tests (`supabase test db`) require Docker and a local Supabase stack. They run in CI only; cite the CI run instead of claiming local database verification.
- `bun test src` currently fails `openai-tool-metadata.test.ts` and then crashes Bun on Windows. The root cause appears to be root Zod 4.6.7 vs the 4.4.3 nested under `@modelcontextprotocol/sdk`; the same suite passes on CI. Do not loosen the test to make Windows green.
