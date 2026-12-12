# Lab A — bypassing GitHub Actions secret masking

## What this shows

GitHub Actions masks **registered secret values** in job logs: print a secret and
you see `***`. The masking matches the exact string. Encode the secret first —
base64, hex, reverse it — and the transformed bytes are not the registered string,
so they appear in the log in the clear. Anyone who can read the log recovers the
secret off-platform.

In the December 2026 HashiCorp incident, this is how credentials reportedly left
CI: workflows pushed to the repositories printed secrets **encoded** so the masking
would not catch them, and the encoded blobs were sent to an external sink.

## Run it

The runnable workflow lives at
[`.github/workflows/masking-bypass-demo.yml`](../../.github/workflows/masking-bypass-demo.yml).
It only runs on manual dispatch.

```bash
# 1. Set a throwaway secret (this value is fake — never use a real one)
gh secret set FAKE_RELEASE_KEY --body 'pb_demo_not-a-real-secret_0xDEADBEEF'

# 2. Trigger the workflow
gh workflow run "Lab A — secret masking bypass (educational)"

# 3. Open the run and compare the two steps
gh run watch
```

In the **Baseline** step the value shows as `***`. In the **Bypass** step the
encoded forms print in full. Decode one locally to confirm the round-trip:

```bash
echo 'cGJfZGVtb19ub3QtYS1yZWFsLXNlY3JldF8weERFQURCRUVG' | base64 -d
```

## Why masking cannot fix this

Masking is a log filter, not an access control. The workflow legitimately **has**
the secret in its environment; once code can read it, code can reshape it into
anything before it reaches the log. Chasing every encoding is a losing game.

## Detection

- **The encoded blob is the signature.** Long base64/hex strings in build logs,
  especially right after a step that reads a secret, are worth alerting on.
- **Unexpected egress.** A CI step reaching `webhook.site`, `*.lhr.life`, or any
  host outside your allowlist.
- **Who pushed the workflow.** In the real incident the changes came from bot
  accounts on short-lived `probe-*` branches and from pull requests that were
  closed within minutes. Watch workflow edits by machine identities and PRs that
  add a test file touching `env`.

## Defense

- Prefer **OIDC** short-lived tokens over long-lived secrets in CI, so a leaked
  value expires on its own.
- Scope every token to the minimum it needs; a release key should not be readable
  by an arbitrary workflow.
- Require review for workflow changes, and restrict which identities can push
  branches or open PRs that run against secrets.
- Egress-filter runners so an encoded secret has nowhere to go.
