# feedbroker

A small helper for Macs that use the Feed Broker. It gives the Mac a key of its own, made in its Secure Enclave, and gets short-lived access with it. It stores no password, and a Mac is let in only when the broker's owner says yes with their passkey.

Apps that need it offer to install it. Without one, in a terminal, this one line. It checks who signed the package before anything from it runs:

```bash
d="$(mktemp -d)" && curl -fsSL -o "$d/zip" https://github.com/lordbleen/feedbroker/releases/latest/download/feedbroker.zip && ditto -x -k "$d/zip" "$d" && codesign --verify --deep --strict -R='identifier "com.kellershome.feedbroker.package" and anchor apple generic and certificate 1[field.1.2.840.113635.100.6.2.6] exists and certificate leaf[field.1.2.840.113635.100.6.1.13] exists and certificate leaf[subject.OU] = "E9PT2EYNL2"' "$d/feedbroker.bundle" && /bin/bash "$d/feedbroker.bundle/Contents/Resources/install-feedbroker.sh"
```

It installs in your own Library folder, without an administrator password, and refuses a package that its maker did not sign. It needs Apple silicon and macOS 15.4 or later.

This repository holds the ready-made package only. It is of no use without access to the broker behind it.
