When an operation fails, Lyra shows why, leaves no partial output on disk, and keeps the staged list so **Try again** works straight away.

## Messages

| Message | What happened | What to do |
| --- | --- | --- |
| Wrong password | The password doesn't open it. The package is untouched. | Try again. Passwords are case-sensitive. |
| No matching key | None of the keys on this computer opens it. | Import the key it was locked with (**Keys → Transfer**), or ask the sender to lock it for your public key. |
| Keys unavailable | Lyra couldn't read the system credential store. | See [Credential store problems](#credential-store-problems). |
| This package is damaged | The file was changed, cut short or corrupted after it was made. | Get a fresh copy. A damaged package can't be partly opened. |
| Not a Lyra package | The file doesn't start with Lyra's header. | It isn't a Lyra package, or was renamed to `.lyra`. |
| Package format version N is not supported | It was made by a newer Lyra. | Update Lyra. |
| Package contains an unsafe entry and was rejected | It holds a symlink, link, device, or a path leading outside its folder. | Lyra never makes packages like this. Treat it as suspicious. |
| Two inputs are both named "…" | Two staged items have the same name, and a package can't hold both at the top level. | Rename one, or put them in a folder. |
| Output already exists | Something with that name appeared while Lyra was working. | Try again, with another name if needed. |
| That password opened N other packages, but not this one | You're decrypting several packages and the password belongs to a different one. | Enter this package's own password. |

## Credential store problems

[[Keys]] and [[History]] both rely on the system credential store. Password-locked packages don't, so they keep working.

- **macOS**: if a Keychain prompt was denied, click **Retry** in Lyra and allow it.
- **Linux**: a Secret Service provider (GNOME Keyring, KWallet) has to be running and unlocked. Minimal window managers often don't start one.
- **Windows**: Credential Manager is part of the system and should just work. If it doesn't, please [open an issue](https://github.com/AVXAdvanced/Lyra/issues).

## macOS says it can't verify the developer

Expected: Lyra isn't signed with an Apple Developer ID. Right-click Lyra in Applications and choose **Open**, or allow it under **System Settings › Privacy & Security**. See [[Installing]].

## The update button only opens a web page

Lyra isn't in a folder it can write to, or the release is marked **Manual**, or you're not on macOS. See [[Updates]].

## A translation reads wrong

Translations marked with a circled "i" were generated with AI and haven't been reviewed. Switch to English under **Settings → General → Language** to read the original, and [open an issue](https://github.com/AVXAdvanced/Lyra/issues) with the language, the text as it appears, and what it should say.

## Reporting a bug

[Open an issue](https://github.com/AVXAdvanced/Lyra/issues) with your Lyra version (**Settings → About**), your OS and version, what you did, and the exact message. Never attach a package you care about, or its password.