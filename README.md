# feedbroker

A small helper for Macs that use the Feed Broker. It gives the Mac a key of its own, made in its Secure Enclave, and gets short-lived access with it. It stores no password, and a Mac is let in only when the broker's owner says yes with their passkey.

Apps that need it offer to install it. Without one, in a terminal:

```bash
curl -fsSL https://github.com/lordbleen/feedbroker/releases/latest/download/get-feedbroker.sh | bash
```

It installs in your own Library folder, without an administrator password, and refuses a package that its maker did not sign. It needs Apple silicon and macOS 15.4 or later.

This repository holds the ready-made package only. It is of no use without access to the broker behind it.
