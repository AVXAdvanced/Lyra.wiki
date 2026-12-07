**Settings → Updates** shows the installed version and checks GitHub for newer releases.

## When Lyra checks

By default, when you open the Updates page, at most once every 6 hours. **Options…** lets you check only by hand, or also at startup and every 6 hours while Lyra is open. Tick **Include pre-releases** there to be offered test versions too (versions with a suffix, such as `0.6.0-beta.1`).

The check only talks to GitHub: `api.github.com` for the list of releases, and `github.com` for the signed manifest that comes with each one. Nothing else is sent.

When there's a newer version, a badge with an arrow appears at the top right of the window. A red dot on it means you haven't looked at that release yet. The Updates page shows the release notes.

## Installing

On macOS, **Update to Lyra …** downloads the new version, checks it, swaps it in for the installed app and restarts. Lyra has to be in a folder it can write to, which Applications is for an administrator account. If it isn't, the button opens the release page instead.

On Windows and Linux, the button always opens the release page.

Some releases are marked:

- **Important**: a red banner next to "Lyra" at the top of the window, and a reminder each time Lyra starts until you update.
- **Manual**: has to be downloaded and installed by hand. Lyra opens its page and won't install it.

## Why you can trust an update

Every release comes with a manifest (`lyra-update.json`) listing its version and the SHA-256 of each download, signed with a release key only the developer holds. Lyra has the public halves of a main and a backup release key built in, and ignores any release without a valid signature. Someone who took over the GitHub account still couldn't push an update to you.

Before installing, Lyra fetches the manifest again, checks the download's size and checksum against it, unpacks only plain files and folders inside `Lyra.app`, and checks the new app's identifier and version. It refuses anything that isn't newer than what you have. The old app is only replaced once all of that passes, and it's put back if the new one can't be moved into place.

## Lyra says it can't install the update

Move Lyra to Applications (or another folder your account can write to) and try again, or download the release by hand from [Releases](https://github.com/AVXAdvanced/Lyra/releases). If you're on a standard (non-administrator) macOS account, downloading by hand is the only option.