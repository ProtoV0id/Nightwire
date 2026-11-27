# NIGHTWIRE

### A pocket-sized OpenPGP tool for the M5Stack Cardputer Zero

Nightwire brings key management and OpenPGP tools to the Cardputer Zero's screen and keyboard. It is a local application built for the device's small display, with GnuPG handling the OpenPGP operations.

> **Beta software:** Nightwire is still under development and has not had an independent security audit. Use disposable test keys and non-sensitive files while testing.

## What Nightwire does

- Imports existing public and private OpenPGP keys and displays their fingerprints.
- Encrypts messages as ASCII-armored text that can be viewed or saved to a file.
- Encrypts and decrypts files using imported keys.
- Optionally signs encrypted messages or files with a selected private key.
- Reports a verified signing-key fingerprint when one is available during decryption.
- Provides a keyboard-driven interface and an application-wheel entry for the Cardputer Zero.

Keys are **imported only**; Nightwire does not generate them. Message decryption currently uses an encrypted file. Signing is optional, so an encrypted item is not necessarily signed.

## Get the beta

Download the available Nightwire `.deb` package for the Cardputer Zero from this beta repository. The current package name is:

```text
nightwire-cardputerzero_0.1.2_all.deb
```

The app targets the Linux-based **Cardputer Zero**, not the original ESP32 Cardputer or Cardputer ADV.

## Install on the Cardputer Zero

1. Download the beta `.deb` above to your Cardputer Zero, or transfer it from another computer.
2. Open the Cardputer's terminal and change to the folder containing the package. For example, if it is in your Downloads folder:

   ```sh
   cd ~/Downloads
   ```

   If a SHA-256 checksum was supplied with the build, compare it with the output of `sha256sum nightwire-cardputerzero_0.1.2_all.deb` before installing.

3. Install the package:

   ```sh
   sudo apt install ./nightwire-cardputerzero_0.1.2_all.deb
   ```

   Enter your Cardputer's password if prompted. APT may need network access to download missing dependencies. If the package is in a different folder, run the command from that folder instead.

4. Open the application wheel and select **Nightwire**. If it does not appear immediately, restart the launcher or reboot the Cardputer.

For testing guidance and known limitations, read [BETA-TESTING.md](BETA-TESTING.md).

## About the project

Nightwire is a work in progress. The aim is to make common OpenPGP tasks approachable on a small, portable device while keeping the interface usable with its built-in keyboard. Feedback on readability, navigation, installation, and test-key workflows is welcome.

Please leave private keys, passphrases, and real message contents out of screenshots, logs, and feedback.
