# Tamper evident is not rollback proof

Every policy change in totem is a signed record in a hash chain: enrollments, presence policy, grants, admin flags, step up approvals. Each record carries an admin device's signature, and the issuer refuses anything unsigned. The issuer host is a verifier and a cache, not an authority.

That gives a real property. A compromised issuer host can mint under the CA, bounded by KMS, but it cannot forge a policy record, alter one, or insert one, because every record carries a signature from a key it does not hold and the chain makes an edit detectable.

It gives a narrower property than it looks like it gives.

## What the chain actually proves

It proves its own internal consistency. That is all a hash chain does.

Delete records from the end and rewrite the recorded tip to match what is left. Now there is no broken link, no gap in the ordinals, and every remaining record still verifies against a real admin signature, because every remaining record is genuine. It is a prefix of the true history and it is internally perfect.

Whatever those deleted records did is undone. The case that matters is un-revoking. Cut back past a `revoke-admin` or a grant revocation and access a human deliberately took away is live again. Policy rebuilds authority by replaying the chain and keeps no separate record of what was revoked, so there is nothing left to contradict the shortened chain.

The README promises durable revocation on its first screen. This is the gap under that promise, and the design doc now says so in the same words rather than describing the chain in terms that imply more.

## Why a local witness is worthless here

The instinct is to write the head somewhere and compare it on start. It does not survive contact with the threat model.

The scenario is a compromised host. That host holds the signing key. Any witness it keeps for itself, in a file, in a second database, in a directory with different ownership, it can also rewrite. Root on the box beats file permissions. A signed witness is worse than useless, because the host can sign a new one and now the forgery carries a valid signature.

There is no arrangement of local storage that produces a value the local attacker does not control. Building one produces confidence instead of a property, which is the most expensive possible outcome: the check is there, it passes, and nobody looks again.

## What the attacker cannot do

Recall a value that has already left the box.

Every agent that talks to the issuer has been shown a chain head. That value is now on a machine the attacker does not have, recorded before the compromise. It cannot be edited retroactively because it is not in the attacker's reach.

So the witness is the fleet. Each agent remembers the highest `(seq, hash)` the issuer has shown it, and on each contact requires the issuer to demonstrate that record is still in the chain it is serving now. An issuer truncated back past that point cannot answer, because answering means producing records it deleted. Substituting a different hash fails against the one the agent is holding. The agent refuses and raises an alarm.

No new box to own and no service to keep up, which is the difference between a property a laptop deployment has and one it reads about in someone else's architecture. The cost is a protocol field, persistent agent side state, and an endpoint that answers a consistency question, so it ships with the versioned agent protocol.

## Restore is a different problem and it is closed

Restoring an old backup rolls the chain back too, and that one is cheap to stop because the live head is right there to compare against.

A restore is refused if the backup ends before the live chain does, which would discard records and any revocation among them. It is refused if both end at the same sequence with different hashes, because that is not a rollback, it is two different chains, meaning something was rewritten or two issuers have been writing under one identity. If the backup is ahead it must carry the live head's own hash at the live head's sequence, or it is not this chain's history.

The live head is re-read under the store lock rather than trusted from before the backup was decrypted, so a record appended during that window cannot slip past.

An operator who genuinely wants an older chain restores into a fresh directory. That is the safer procedure anyway, and the refusal names it.

One case stays open by construction: a live chain at sequence zero passes, because there is nothing to roll back. That is the fresh box the restore path exists for, and it is also what an attacker gets by deleting the database first. No local check distinguishes them. That is the same missing value as above, and it is why the fleet check is the real answer rather than a nicety.

## Until then

The issuer states its head at open and after every restore. The log stream already leaves the box, so this puts the value somewhere a human can compare yesterday against today.

It is not the check. An attacker holding the host holds the log emitter and can decline to emit or emit a lie. It catches operator error and a clumsy rollback, and the code says that where someone might otherwise conclude the property is covered.

Full reasoning is in `docs/totem-design.md` and decision 38 in `docs/totem-design-decisions.md`.
