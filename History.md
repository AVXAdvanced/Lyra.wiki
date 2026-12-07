The **History** tab lists the packages you've made on this computer. Search it, expand an entry to see what went in, decrypt a package straight from the list, show it in Finder or Explorer, or remove the entry.

An entry records where the package is, when it was made, its size, how many items and files went in and their size before encryption, and, if **Remember file names** is on, the names of the top-level items (up to 12, then "and N more").

It never records the password, file contents, or where the original files were. The list keeps up to 1,000 entries, oldest dropped first; **Keep entries for** can trim it to 30 days or a year.

## How it's protected

The history file (`history.age`) is encrypted with an age key of its own, and that key is kept in the system credential store, not next to the file. A copy of the history file is useless without it.

| System | Credential store |
| --- | --- |
| macOS | Keychain |
| Windows | Credential Manager |
| Linux | Secret Service (GNOME Keyring, KWallet, …) |

On macOS and Linux, the file and its folder are readable only by your account.

## When History is unavailable

If Lyra can't reach the credential store, it keeps no history at all rather than an unencrypted one. The History tab says what went wrong and offers **Retry**.

- **"Lyra wasn't given access to…"**: the system refused. On macOS, this usually means a Keychain prompt was denied; click **Retry** and allow it this time.
- **Linux**: no Secret Service provider is running, or the keyring is locked. Install or start GNOME Keyring or KWallet and unlock it, then click **Retry**.

Encrypting and decrypting work either way.

## When the history can't be opened

If the key is gone, for instance after the Keychain was reset or Lyra was moved to a new computer, the old history can't be decrypted. Lyra won't replace it behind your back. It offers **Start over**, which deletes the old history and makes a new key.

Your packages aren't affected. They only depend on their own passwords or keys, and you can still decrypt them by dropping them on Lyra.

## Turning it off

**Clear history** empties the list. Turning off **Keep a history** in **Settings → General** deletes the history file and its key, after asking.