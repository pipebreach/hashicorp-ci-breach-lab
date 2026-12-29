# hashicorp-ci-breach-lab

A small, **synthetic** lab that reproduces the two techniques at the center of the
HashiCorp CI incident of December 2026 — on throwaway infrastructure, so you can
see each one work instead of taking a headline's word for it.

It accompanies a two-part write-up on [pipebreach](https://pipebreach.com):

- **[Part 1](https://pipebreach.com/posts/hashicorp-ci-breach-part1/), the anatomy:** how secrets were pulled out of CI past GitHub's log
  masking → **Lab A**.
- **[Part 2](https://pipebreach.com/posts/hashicorp-ci-breach-part2/), the trust model:** what a stolen signing key does and does not buy an
  attacker → **Lab B**.

## Safety and scope

This repository **does not touch HashiCorp**, its keys, its domains, or its
releases, and it impersonates no real vendor.

- Lab A runs only on manual dispatch and uses a **dummy** repository secret; its
  "exfil" never leaves the job log.
- Lab B builds a **fictional** vendor ("Acme Corp") and a **throwaway** GPG key in
  an isolated keyring under `build/`. Nothing it produces is a real release.

It is published for defenders and researchers: the point is to understand the
mechanism and how to detect and stop it. Use it only on infrastructure you own.

## Labs

| Lab | Technique | Reproduces |
|-----|-----------|------------|
| [`labs/01-actions-secret-exfil`](labs/01-actions-secret-exfil) | Encoding a secret to bypass Actions log masking | How the credentials left CI |
| [`labs/02-signature-trust`](labs/02-signature-trust) | A forged, validly-signed checksum file | Why "a valid signature" is not the control you think it is |

### Run Lab A

```bash
gh secret set FAKE_RELEASE_KEY --body 'pb_demo_not-a-real-secret_0xDEADBEEF'
gh workflow run "Lab A — secret masking bypass (educational)"
```

Then read the run's logs. See [`labs/01-actions-secret-exfil/README.md`](labs/01-actions-secret-exfil/README.md).

### Run Lab B

```bash
cd labs/02-signature-trust
./run.sh          # build, sign, forge, and check against a pinned hash
./run.sh clean    # remove the throwaway keyring and artifacts
```

Requires `gpg`, `shasum` and `tar`. See [`labs/02-signature-trust/README.md`](labs/02-signature-trust/README.md).

## Disclaimer

Educational security research. No warranty. The authors are not responsible for
misuse. Nothing here is a working attack against any third party.

## License

MIT. See [LICENSE](LICENSE).
