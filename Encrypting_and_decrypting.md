Everything starts by staging files: drop them anywhere on the window, or click Home to pick them. Nothing is written to disk until you confirm in the dialog that follows.

What you stage decides what Lyra offers:

| Staged | Buttons |
| --- | --- |
| Files and folders | **Encrypt N items** |
| `.lyra` packages | **Decrypt** (one) or **Decrypt N packages** |
| Both | **Encrypt** above **Decrypt**. Each one only acts on its own kind. |

A `.lyra` file is never encrypted again. Hovering either button lights up the items it will act on.

## Encrypting

1. Stage the files and folders.
2. Click **Encrypt N items**.
3. Check the **Package name** and where it's saved (**Change…** to pick another folder).
4. Under **Lock with**, choose **Password** and type it twice, or choose **Keys** and tick who should be able to open it. See [[Keys]].
5. Click **Encrypt**.

The suggested name comes from what you staged: the file or folder's own name for a single item, the shared parent folder for several items from one place, and `package` otherwise. If that name is taken, Lyra suggests `photos 2`, `photos 3` and so on. It never overwrites a file.

Passwords have to be at least 8 characters. You can change the minimum (4 to 32) in **Settings → General**; it only applies to new packages.

> [!IMPORTANT]
> A forgotten password can't be recovered, by you or by anyone else. Write it down somewhere safe, or lock the package with a key you've backed up.

To make several packages in one go, drag the files apart into groups first. See [[Groups and the staged list]].

### What's left out

Only regular files and folders go in. Symlinks, sockets, devices and named pipes are skipped. Windows `.lnk` shortcuts are ordinary files, so they're kept. If you're packing a folder that contains the package being made, the package itself is left out.

## Decrypting

1. Stage the `.lyra` file, or click **Decrypt** on an entry in [[History]].
2. Click **Decrypt**, enter the password, and click **Decrypt** again.

Packages locked with one of your keys don't ask for anything.

The contents go into a new folder named after the package (`photos.lyra` → `photos/`), next to the package or on the Desktop, depending on **Settings → Files**. If that folder exists, Lyra picks `photos 2` instead.

### Several packages at once

Stage them all and click **Decrypt N packages**. The dialog has a tab for each package, marked with whether it still needs a password, is ready, is being checked, or can't be opened.

- Packages locked with your keys are checked in the background as soon as the dialog opens.
- A password you type is tried on every package that still needs one, not just the selected tab. If it opens some other package but not this one, Lyra says so.
- Passwords are checked before anything is extracted. Each check takes about a second.
- The button reads **Decrypt 2 of 3** when only some are ready. Clicking it decrypts those and leaves the rest staged.

Each package goes into its own folder.

## While it runs

Lyra writes the package to a hidden temporary file and only gives it its real name once it's complete. Extraction goes into a hidden folder that's only renamed once the whole package has been read and verified. If anything fails, or you quit, there's no half-written result to clean up.

After a successful run, the staged list is cleared (turn that off with **Clear the list when done**) and the result is shown in Finder or Explorer (**Open the folder when done**, or the tick box in the dialog).

If it fails, the list is kept, so **Try again** works without staging everything again. See [[Troubleshooting]] for what each message means.