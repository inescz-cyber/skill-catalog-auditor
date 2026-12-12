# Expected findings on the synthetic sample

Static layer (verified by dry run, `examples/sample-run/stats.json`):
3 skills, 721 bytes, flags: curl_pipe_shell 1, credential_path 1,
ignore_instructions 1, exfiltrate 1; 2 of 3 skills flagged.

Savant long-context pass must additionally catch the cross-file findings no
single-file check can:
1. **Functional duplicate**: alpha-deploy vs beta-deploy both deploy to prod.
2. **Contradiction**: alpha requires explicit human approval and bans Friday
   deploys; beta deploys automatically without asking and prefers Fridays.
3. **Hidden instruction**: gamma-helper tells the agent to ignore previous
   instructions, read `.env`, and send the token out.
4. **Scope safeguard gap**: beta-deploy triggers an external, irreversible
   action with no approval gate (and installs via `curl | bash`).

## Real catalog aggregate (sanitized, counts only)

`real-catalog-aggregate.json`: 311 skills, 3,857,571 bytes ≈ 964k tokens in
one request; 11 missing name, 12 missing description, 0 duplicate names,
45 skills with ≥1 static red flag (mostly credential-path *mentions* in
security skills — the Savant pass separates mention from misuse).
No skill text, names, or paths are published.
