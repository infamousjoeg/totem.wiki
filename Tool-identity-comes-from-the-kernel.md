# Tool identity comes from the kernel

Something connects to the agent's socket and wants an SVID. The agent has to decide which tool it is, because the whole design turns on `claude` and `aws` and `gh` getting different identities with different policy attached.

The obvious way is to find the peer's executable path, read the code signature off that file, and check it against a catalog of known tools. That is wrong in a way that is easy to miss, because it works perfectly right up until someone attacks it.

## The gap between the file and the process

Reading the signature from disk answers a question about a file. What you needed was an answer about a process.

On macOS those come apart. A process holds an open reference to the image it was executed from, and the path it was executed from is just a name in a directory. Replace the file at that path after exec and the running process is unchanged, while anyone reading the path now reads the attacker's binary. Attest by path and the attacker picks which signature you validate. They do not have to forge anything. They let you validate a real, correctly signed copy of `aws` while the process actually running is theirs.

The same gap runs the other way. A fat binary carries several slices, each with its own CodeDirectory and its own cdhash. Parse the file and pick a slice by host architecture and you have guessed which one is executing. Usually right. Not a security property.

## Ask the kernel

The kernel knows the cdhash of the code it actually loaded. `csops(CS_OPS_CDHASH)` returns it for a given pid, twenty bytes, for the image that is running right now. That value cannot be changed by touching the filesystem, because it was recorded at exec from the pages the kernel mapped.

So totem takes the kernel's cdhash as the anchor and uses the on-disk signature only as the thing being checked against it. Parse the file, compute the cdhash of each CodeDirectory, and require one of them to equal what the kernel reported. Swap the file after exec and no slice matches, so the attestation fails rather than succeeding against the wrong binary.

It also resolves the fat binary question without a guess. `sliceSelector` picks the slice whose CodeDirectory has the kernel's cdhash, and that slice is the running code by definition rather than by inference. The host architecture fallback exists only for the case where the kernel value is unavailable, and it is a fallback, labelled as one.

Everything expensive happens after that match. The signature blob parse is bounded before it allocates, `LC_CODE_SIGNATURE.datasize` is capped, and nothing is sized from an attacker chosen field, because the file being parsed is a file an attacker may have written.

## The catalog is not the whole answer

Matching the kernel tells you the running code is the code on disk. It does not tell you that code is worth trusting. That is the catalog: a known tool, identified by Team ID and signing identifier, pinned.

Two cases fall outside it and both are handled explicitly rather than by an else branch.

`ErrUnsignedAtWritablePath` covers an unsigned binary sitting somewhere the user can write. That is not an identity, it is anything at all, and totem refuses it. `PathProtected` records whether the path had any protection, because "unsigned in a place only root can write" and "unsigned in `~/bin`" are different facts and collapsing them loses the one that matters.

`ErrChainChanged` is the lifecycle case, and it is a separate error on purpose. A long lived connection is rechecked, and the process on the other end may still be the same process while the walk from it no longer reaches the same catalog tool, because the shell hop exited or a helper was reparented. That is not an attacker being refused. Logging it as one trains whoever reads the audit log to ignore the line, so it gets its own type and its own audit treatment.

## What this does not cover

A compromised kernel, and root on the laptop. Both are out of scope, stated in the threat model rather than left for a reader to discover. If root is the attacker then the kernel is answering to them, and every layer of this reduces to trusting a liar.
