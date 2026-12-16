# PocketCart

PocketCart is an Android app for passing files between two phones over a local Wi-Fi network or mobile hotspot. It wraps files in an encrypted "cartridge" and sends them through a temporary local link. No account or cloud storage is needed.

**Testing build:** PocketCart is still in testing. I do not recommend feeding critically important things into it. Keep another copy of any file you cannot afford to lose.

## Features

- Mint a cartridge from one file as a raw payload, or from several files packed into a deterministic ZIP.
- Encrypt the payload on the device with AES-256-GCM and show its SHA-256 fingerprint.
- Label the cartridge and pick a shell style.
- Host a cartridge on a temporary local link and show a QR code.
- Scan the QR code or paste the link on the receiving phone to claim the cartridge.
- Verify and decrypt the cartridge on the receiving device, then save it to the local vault.
- Export a vault copy with Android's file picker.
- Wipe the sender copy after the first claim, with an optional request to delete the original files.
- Retro cartridge artwork, CRT scanlines, and 8-bit sound effects.

## Download

Get the APK from the [Alpha release](https://github.com/Kasai-Kitsune/PocketCart-/releases/tag/Alpha):

[Download PocketCart.apk](https://github.com/Kasai-Kitsune/PocketCart-/releases/download/Alpha/PocketCart.apk)

APK details:

- Package: `com.example.pocketcart`
- Version: 1.0 (version code 1)
- Minimum Android version: Android 8.0 (API 26)
- Size: about 36 MB
- SHA-256: `c9460783010b51df752efd8c50bd6ce624b44bb0a440c0ce4bd45ce93fe01cbf`

The current APK is a debug build. Android may ask you to allow installs from an unknown source.

## How a transfer works

1. On the sender phone, select one or more files, enter a label, choose a shell, and mint the cartridge. The app prepares and encrypts the payload, then starts the local link.
2. On the receiver phone, scan the sender's QR code or paste the link, then claim the cartridge.
3. Only ciphertext travels over the link. The encryption key sits after the `#` in the QR link and is not sent to the sender.
4. The receiver checks the SHA-256 fingerprint, decrypts the payload on the device, and saves it to the vault. The sender is told to eject only after the check passes.
5. The sender copy is wiped. If you selected the option, Android is asked to delete the original files. Android may show its own confirmation prompt.

Keep both devices awake and on the same Wi-Fi network or hotspot until the transfer finishes. The cartridge is single use, and the local link stops after the claim or when hosting is stopped. Only share the QR code with the person who should receive the cartridge.

## Notes

- Use a hotspot if a Wi-Fi network blocks direct connections between devices.
- The camera permission is for scanning QR codes. You can paste a link instead.
- Hosting uses a foreground notification while the local link is active.
- The link rejects public internet addresses and accepts only local Wi-Fi or hotspot addresses.

## License

Apache License 2.0. See [LICENSE](LICENSE).
