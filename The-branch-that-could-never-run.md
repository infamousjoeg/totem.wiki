# The branch that could never run

Grants are the delegation primitive. A human signs one with a fingerprint, it lasts up to 47 days, and an agent operating under it gets credentials without a human in the loop each time. They are recorded in the same hash chain as everything else, so they survive the process that created them.

They did not survive the process that created them. Restart the issuer and every grant was dead until a human re-approved it. The maximum duration was decorative, because nothing reached it.

## What the code looked like

The replay path read a grant record, verified it, and then did this:

```go
if r, ok := any(i.cfg.Grants).(interface{ Restore(presence.Grant) error }); ok {
    if err := r.Restore(presence.Grant{ ... }); err != nil {
        return err
    }
}
```

`i.cfg.Grants` is a `*presence.Registry`. Concrete type, known at compile time. `Registry` had no `Restore` method, so that assertion could never be true and the body could never execute. Not a branch that fails under some condition. A branch the compiler already knew was unreachable, sitting in a file everyone had read.

Above it was an honest comment explaining that the registry had no restore path and that this was where a grant would re-enter if one were ever added. Every word of it true.

That combination is the whole story. An accurate comment describing a gap, next to code shaped like the gap being handled. Read together they say "considered, and dealt with." Nothing was dealt with.

## Why nothing caught it

Both test suites were green and each package was internally consistent, which is the signature of a defect that lives in a seam rather than in a package.

The registry's tests covered creating grants, narrowing them, revoking them, and every expiry boundary. The persistence tests covered writing a grant record, replaying it, and verifying its signature. Both sets passed honestly.

No test ever replayed a grant and then used one. That single missing step is where the whole property lived, and it belonged to neither owner: the registry does not know about replay, and the persistence layer does not know what a usable grant feels like. Each side tested its half and both halves were fine.

Type assertions to an optional interface are the normal way to ask "does this thing happen to support X." They are load-bearing when the field is itself an interface and implementations differ. Against a concrete type the question is already answered, at compile time, and the code is decoration. The lint that would catch this is not one anybody runs.

## The fix, and the part worth stealing

The obvious repair is to add `Restore` and call it. That produces a new problem immediately: a method that installs a grant under a chosen id, with a chosen scope and expiry, and no presence proof, is a grant forging primitive if anything can reach it from a request.

The argument for why it is safe to exist is real but conditional. The presence proof is not being skipped, it already happened and is in the chain; the caller re-verifies the record against the signer's enrolled presence key before calling; what gets reloaded is admin signed, presence proven and hash chained. All true, and all of it depends on `Restore` being unreachable outside replay.

A comment saying "only call this during replay" would hold exactly as long as everyone remembers. So the type holds it instead. A registry is created in a restoring state. While restoring, `Restore` works and `Sponsor` and `Open` refuse. `Seal` ends that state permanently, and afterwards `Restore` refuses and `Sponsor` is the only way a grant comes into being. There is no unseal.

The failure modes both point the safe way. An issuer that forgets to seal fails loudly on its first request instead of quietly serving a half loaded tree. An issuer whose replay fails partway leaves the registry unsealed and refusing writes.

Four more properties came out of building it, and the last two were not in the original request:

`Restore` never overwrites an id already held. A restore that replaces is a rollback primitive, which is the same family as [[Tamper evident is not rollback proof]].

It re-validates against the constants as they stand now, rather than trusting that a record was legal when it was signed. Otherwise lowering a ceiling would bind new grants and grandfather every old one, which is the opposite of what a ceiling is for.

A restored child is re-checked against its restored parent: lineage must match, scope must fit, expiry must not exceed. Lineage is verified true rather than believed, so read time ancestor revocation keeps meaning something after a restart.

Revocations of ids the registry does not hold are recorded rather than dropped, and a grant restored later under that id arrives revoked. A dropped revocation during replay is un-revoking through a different door.

## The general shape

A gap that has been noticed and written down is not the same as a gap that has been closed, and code placed next to the note about it will be read as the closing. The reviewer's eye stops at the comment.

The test that would have caught it was not a better unit test on either side. It was the one that crossed the seam: persist a thing, restart, then actually use it. Wherever two packages each own half of a property, the assertion that matters is the one neither of them can write alone.
