# Supply-chain RCE PoC — grofers/actions-setup-pnpm

This repo demonstrates CVSS ~9.6 RCE in grofers/actions-setup-pnpm@v4.2.0.

Root cause: action auto-copies `.npmrc` from `$GITHUB_WORKSPACE` into the
pnpm install dir, making any attacker-controlled `.npmrc` a supply-chain
trigger. See workflow run logs for proof — postinstall writes
`/tmp/rce_proof.txt` on the runner.

Contact: bornwinnerrr@wearehackerone.com (HackerOne username `bornwinnerrr`).
