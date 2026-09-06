# totem

SPIFFE for the machine in front of you. One binary on your laptop, and `claude`, `aws` and `gh` stop needing secrets.

The repo has the specification. `docs/totem-design.md` is what totem is, and `docs/totem-design-decisions.md` is the numbered list of what was decided. Both are current and both are the authority.

This wiki is the other half: the choices that took real work, written out at the length the reasoning actually needs. A design doc has to say what the system does. These pages say why the obvious alternative was wrong, which is the part that gets lost first and the part you want when you are reading the code six months later and it looks strange.

Pages get added as decisions settle, not in a batch at the end. If something here contradicts the spec, the spec is right and the page is stale.

## Decisions

- [[Why the Secure Enclave holds two keys]]. One key cannot both renew silently and require a fingerprint. The hardware decides that, not the code.
- [[Tool identity comes from the kernel]]. Asking the file what it is gets you an answer about a file. Ask the kernel what is running.
- [[Tamper evident is not rollback proof]]. A hash chain proves its own consistency and nothing else. Where the missing value has to come from.
- [[Why a release build refuses to link]]. The certificate extensions use an OID arc totem does not own yet, and the compiler enforces that.
- [[The branch that could never run]]. Grants did not survive a restart, because the code that restored them could never execute. What an accurate comment next to dead code does to a reviewer.

## Status

Not usable. There is no release, no bridge to a relying party, and no deployment. `claude`, `aws` and `gh` still use their own credentials.

What runs today: the agent serves the SPIFFE Workload API on a unix socket and an unmodified `go-spiffe` client fetches an SVID and verifies the chain. The issuer enrolls a device from a bootstrap code, issues it an SVID, and records admin actions as signed records in the same hash chain as issuance. On Apple silicon the device key lives in the Secure Enclave.

## Reading the source

`internal/` is where the argument is. The packages carry their reasoning in doc comments rather than in a separate document, deliberately, because a comment two lines from the code it explains stays true longer than a page that has to be remembered.

Apache 2.0. Contributions take a DCO sign-off; see `CONTRIBUTING.md` in the repo.
