# Why the Secure Enclave holds two keys

A device has one identity, so the first design had one key. That key would live in the Secure Enclave, sign the issuer's challenge at enrollment, sign it again at every renewal, and sign it once more when a human needed to prove they were sitting there. One key, one identity, nothing to keep in sync.

It does not work, and the reason is in the hardware rather than in the code.

## What a presence ACL actually does

A Secure Enclave key is created with an access control. Give it `kSecAccessControlUserPresence` and the SEP gates every signature that key ever produces on a live Touch ID or a passcode. Not the first one. Not the ones the application decides are sensitive. Every one.

That is the property you want. It is why the presence gate is worth building on: the refusal happens inside the secure element, so a process that has already compromised the agent still cannot get a signature out of that key. It does not have to defeat our check, because our check is not the thing standing in the way.

There is no flag to suppress it for one call. There is no `LAContext` you can pre-authorize and hand to the signing operation to make it quiet. The ACL is a property of the key, fixed when the key is created.

## The collision

The spec requires two things of a device key that turn out to be incompatible for one key.

SVIDs are short lived and renewal is continuous. The agent renews in the background, on a timer, while the laptop is closed or the developer is in a meeting. That signature has to be silent.

Presence assertions must be gated on a real human. That signature has to prompt.

One key with a presence ACL prompts for the renewals, which means a fingerprint every few minutes, forever. One key without a presence ACL renews silently and its presence assertions are gated by nothing except our own code deciding to call the prompt first, which is a check an attacker who already has the process can skip.

The second option is the dangerous one, because it looks like it works. Everything passes. The prompt appears in every test. The property is gone and nothing says so.

## What totem does

Two keys, both in the Secure Enclave, both non-exportable.

The device key has no presence ACL. It signs renewals and it signs them silently, which is what the renewal path needs.

The companion key is created with a user presence ACL. It signs presence assertions, and every signature it produces is gated by the SEP. Compromise the agent completely and you still cannot make this key sign, because the thing refusing you is not running on the CPU you own.

The spec permits this in a clause that reads like a throwaway until you have hit the problem: "the device key, or a companion key, is created with a user-presence access control."

## The consequence you have to get right

Enrollment sends both public halves to the issuer. If it sends only one, presence assertions verify against the wrong public key and every one of them fails, or worse, the issuer verifies a presence assertion against the key that is not presence gated and the gate becomes decorative.

`Platform.PresencePublic()` exists as a required method on the interface for exactly this reason. It is not a convenience accessor. An implementation that returns the device key from it compiles, passes a naive test, and silently removes the property the companion key exists to provide. The interface documents that, at the method, where someone writing a new platform backend will read it.

## What this costs on other platforms

Hardware with no presence capability at all enrolls with `presence: none`. That is recorded, carried on the identity, and visible in `totem status`. Exchanges still work. The system does not pretend a machine has a fingerprint reader it does not have, and it does not refuse to run there either.

Linux TPM support compiles and has never run on real hardware. That is a known gap and it is listed as one.
