# Why a release build refuses to link

Run `go build -tags release ./internal/ca/...` today and it fails. That is deliberate, it is the only thing standing between totem and a real interoperability problem, and it stays until someone at IANA sends an email.

## What the extensions need

totem puts four things in the certificates it issues that X.509 has no standard field for: the device's protection level, the presence state the credential was minted under, the tool anchor, and the grant ID.

Custom extensions need an OID, and an OID has to come from an arc you actually control. Inventing one is not a formatting choice. Two systems that both invent under the same numbers now disagree about what a certificate means, and certificates outlive the decision by years. The private enterprise arc exists for this: `1.3.6.1.4.1.<your number>`, where the number is a Private Enterprise Number assigned by IANA, free, permanent, and yours.

totem's arc is `1.3.6.1.4.1.62733.1.x` and 62733 is not totem's. It is a placeholder chosen to be structurally correct so the encoding, the parsing and the tests are all exercising the real shape. The application is in process. Until it is granted, every certificate totem issues carries extensions under a number belonging to somebody else or to nobody.

That is fine for development, where nothing has escaped the machine. It is not fine for a release, because a released binary mints certificates that outlive the mistake.

## Not a comment

The natural way to handle this is a TODO. Someone reads it at the right moment, does the two edits, ships.

Nobody reads it at the right moment. The right moment is the one where somebody is cutting a release and thinking about anything except OID arcs.

So the constraint is a compile error instead:

```go
const OIDArcProvisional = "the x509 extension OID arc is still placeholder PEN 62733, not a registered IANA assignment"
```

`release_gate.go` turns that string's length into an array size under `-tags release`. Non-empty means a negative length, and a negative array length is a compile error, not a runtime one. There is no way to produce a release build while that constant has content. It cannot be skipped by a busy person, and the error text is the explanation rather than a pointer to one.

Two edits release it, and they belong in one commit: replace 62733 with the assigned number, set `OIDArcProvisional` to `""`. The gate exists to make sure they happen together, because doing the first without the second is the failure that ships wrong certificates while looking finished.

## The gate has its own gate

An armed gate that nothing fires is not a gate. Plenty of build time refusals stop working quietly, and the way you find out is at the moment you needed them.

So CI has a job that succeeds when the release build is refused. It runs the release build, and fails if it links.

```yaml
- name: a release build must refuse a provisional OID arc
  run: |
    if go build -tags release ./internal/ca/... 2>/dev/null; then
      echo "a release build linked while the OID arc is still provisional."
      echo "if a real PEN was registered, invert this job; do not delete it."
      exit 1
    fi
```

When the PEN arrives this job starts failing, correctly, because the thing it asserts has stopped being true. The instruction is in the job: invert it, do not delete it. The inverted form is worth as much as this one, since a release that stops refusing for the wrong reason and a release that stops refusing for the right one look identical from outside.

## The general shape

This is a constraint that must hold at a moment nobody will be paying attention, so it is enforced by something that does not require attention, and the enforcement is itself tested. A check nobody has watched fail is a check nobody has any reason to believe.
