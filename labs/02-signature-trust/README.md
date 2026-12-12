# Lab B — signature trust vs. a stolen signing key

## What this shows

HashiCorp signs releases with a **detached GPG signature over the `SHA256SUMS`
file** — not over each archive. The chain is: the signature vouches for the
checksum file, and the checksum file vouches for the archive. Terraform providers
work the same way: a `SHA256SUMS` signed with the publisher's key, verified at
install time.

That chain has a sharp edge. An attacker who holds the signing key does not need
to break any crypto. They rebuild the artifact, **regenerate the checksum file**
over the malicious bytes, and **re-sign it**. Now:

- `gpg --verify` reports **Good signature** — the key is genuine.
- `shasum -c` reports **OK** — the archive matches the checksum file.

Both of the steps the docs tell you to run pass, on malicious bytes.

The control that still works is the one that does not trust the signature at all:
the hash **pinned** in `.terraform.lock.hcl` before the theft. The forged artifact
has a different hash, so the pin rejects it.

## Run it

```bash
./run.sh          # build, sign, forge, verify, and check against the pin
./run.sh clean    # remove the throwaway keyring and build artifacts
```

Signed artifacts land under `build/` (git-ignored). The throwaway keyring lives in
a short-lived `/tmp` directory and is deleted when the script exits, so the lab key
never enters your real keyring. (It is kept out of `build/` only because a long
`gpg-agent` socket path fails on macOS.)

## What to look for in the output

- Step 3: the genuine build verifies, and the user pins its hash.
- Step 5: the **trojaned** build also shows `Good signature` + `OK`.
- Step 6: the pinned hash and the shipped hash differ → **REJECTED**.

## What a stolen key does *not* buy

- **Delivery.** A signature only produces trusted bytes. To reach users the
  attacker still needs a distribution path — a release-host or registry publishing
  token, or a way to redirect downloads. Signing and shipping are separate steps.
- **Already-pinned installs.** An existing lock file keeps working, as Step 6
  shows.
- **Silence forever.** Rotating and revoking the key invalidates every forgery
  made with it — which is exactly why the vendor's response time matters.

## The gap this exposes

GPG detached signatures have **no public transparency log**. Unlike a
sigstore/Rekor record, a signature made with a stolen key leaves no public trace,
so misuse is invisible until someone notices and the key is revoked. A
transparency log over release artifacts would turn silent abuse into a detectable
event.
