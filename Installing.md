## macOS

Official builds are only published for macOS for now. Download `Lyra-<version>.dmg` from [Releases](https://github.com/AVXAdvanced/Lyra/releases), open it and drag Lyra onto the Applications shortcut. The app is a universal binary, so the same download runs on Intel and Apple Silicon Macs.

The app has an ad-hoc signature, not an Apple Developer ID, so the first time you open it macOS says it can't verify the developer. Either right-click Lyra in Applications and choose **Open**, or open it once, then allow it under **System Settings › Privacy & Security**. You only have to do this once.

Keep Lyra in Applications (or another folder you can write to). Lyra installs its own updates on macOS, and it can't replace itself in a folder it isn't allowed to write to. See [[Updates]].

## Windows and Linux

There are no official builds yet. Lyra should work on both, but it hasn't been tested there, and you'll need to build it yourself: see [[Building from source]].

On Linux, [[History]] and [[Keys]] need a Secret Service provider running, such as GNOME Keyring or KWallet. Most desktops start one for you. Without it, encrypting and decrypting with a password still work.

## Removing Lyra

Delete the app. Its settings, history and key list stay behind in the folders listed under [Where Lyra keeps its files](https://github.com/AVXAdvanced/Lyra#where-lyra-keeps-its-files); delete those too if you want them gone.

> [!CAUTION]
> Your secret keys live in the system credential store (Keychain, Credential Manager or Secret Service), not in those folders. Back them up from **Keys** before you remove anything, or every package locked only to them is lost.