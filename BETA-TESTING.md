# Nightwire beta testing

Nightwire is an unaudited prototype. It has not completed an independent security review or a verified end-to-end test on the Cardputer Zero. Use disposable, passphrase-protected test keys and files with no sensitive information. Do not use real private keys, real messages, or important files for this beta.

## Before sharing a build

The package builder deliberately stages only `nightwire.py`, `nightwire_gui.py`, and generated launcher metadata, wrapper, and icon. It does not intentionally package the GnuPG keyring. Inspect the actual package you plan to share on the computer where it was built:

```sh
dpkg-deb --info dist/nightwire-cardputerzero_0.1.2_all.deb
dpkg-deb --contents dist/nightwire-cardputerzero_0.1.2_all.deb
sha256sum dist/nightwire-cardputerzero_0.1.2_all.deb
```

Review the listed paths for unexpected files before distributing. A package listing cannot prove that its source code or dependencies are safe. Do not share your Cardputer's home directory, GnuPG keyring, backups, private keys, passphrases, screenshots containing sensitive material, or diagnostic logs without reviewing them. The GitHub repository is private; adding someone as a collaborator gives them access to its history as well as its current files.

## Privacy limitations

- Private keys are held in a separate GnuPG home, but Nightwire does not enforce passphrase protection when importing. An unprotected key may remain unprotected. Device storage, swap, filenames, and metadata are not automatically encrypted.
- Decrypted output is plaintext. A hidden `.nightwire-*` temporary file is created in the destination directory and can survive a crash or sudden power loss. Ordinary deletion does not guarantee secure erasure.
- There is no vault login or automatic five-minute lock. GnuPG's agent can cache passphrases. Python and the operating system cannot guarantee that sensitive data is erased from memory.
- The application source contains no explicit telemetry client and disables GnuPG automatic key retrieval, but that is not a guarantee that the operating system or GnuPG cannot access a network. For an offline test, turn off networking on the device.
- Verify each recipient's entire key fingerprint through an independent trusted channel. Signatures are optional; a valid signature identifies a key, not necessarily its owner.
- File transforms use hard links to publish results; FAT/exFAT destinations may fail. Use a Linux filesystem for test output.

Please report app version, steps, and error messages, but remove key material, passphrases, plaintext, and private paths from any screenshots or logs. Keep a separate backup of any keys you care about.

