# enclave-terminal

> Locked-down terminal server for Enclave: per-user Wayland/RDP sessions with LibreOffice and file tools, sandboxed apps.

**Status:** planned. Design is specified; implementation has not started yet.

## What it is

The terminal server, where all work happens. Each person gets their own Wayland session, exported over RDP through an SSH tunnel with FIDO2 keys. File manager, text editor, LibreOffice (no macros, no Java, no network), PDF and image viewers and archive tools, each app sandboxed. Clipboard, drives, printing, audio and USB redirection are disabled.

enclave-terminal is one component of **[Enclave](https://github.com/enclave-system)**, a high-security operating system ecosystem
in which sensitive data never leaves a sealed network. All Enclave systems are built on
[enclave-base](https://github.com/enclave-system/enclave-base): a hardened Linux kernel, Secure Boot with own keys,
a signed unified kernel image, a dm-verity protected read-only `/usr` and TPM-bound, integrity-protected encrypted state.

## Principles

- Data never leaves the enclave network.
- Everything is encrypted, at rest and in transit.
- No package manager, no login shell, no writable system on production devices.
- Fail closed: any integrity or policy violation powers the system off.
- User interfaces are multilingual (English and German first) and support dark and light mode.

## Branches

- `main`: stable, released state.
- `dev`: integration branch; feature branches merge here first.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0, see [LICENSE](LICENSE). Derivative works must keep the [NOTICE](NOTICE) file and credit Enclave as their origin.
