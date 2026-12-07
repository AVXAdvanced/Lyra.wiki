A key replaces the password. A package locked with your key opens on your computer without asking for anything, and you can lock a package for someone else with their public key, so no password has to change hands.

Each key has two halves:

- The **secret key** opens packages. It's kept in the system credential store (Keychain, Credential Manager or Secret Service) and never written to disk in readable form.
- The **public key** (`age1pq1…`) can only lock packages. It's safe to send to anyone.

Lyra's keys are age hybrid post-quantum keys (ML-KEM-768 + X25519).

## Making your first key

Open the **Keys** tab and click **Create a key** (later ones come from **New key**). It becomes your default key, ticked automatically whenever you encrypt with **Keys**. Lyra then asks you to back it up. Do it now.

> [!IMPORTANT]
> A key that only exists on one computer dies with that computer, and so does every package locked only to it. Keys that have never been backed up are marked in **Your keys**.

## Backing up a key

Expand the key under **Your keys** and use either:

- **Export key file…** saves a `.lyrakey` file, encrypted with a passphrase. Lyra generates the passphrase by default (24 characters, like `K3F9-2QXA-7MLD-0PRT-WB4E-HN6C`) and only shows it on screen, so copy it down before closing the dialog. You can use your own password instead, as long as it meets the minimum length.
- **Recovery key…** shows the secret key as text (`AGE-SECRET-KEY-PQ-1…`) to write on paper and keep somewhere safe.

Keep the key file and its passphrase apart: the file in cloud storage or on a USB drive, the passphrase on paper or in a password manager. Someone who has both can open everything locked to that key.

## Moving a key to another computer

On the new computer, go to **Keys → Transfer** and choose **Import a key file** (then type the passphrase) or **Enter a recovery key**. Capitals, spaces and look-alike characters (O and 0, I and 1) don't matter when typing a generated passphrase.

## Sharing with someone

1. Send them your public key: **Copy**, or **Save…** for a `.lyrapub` file.
2. They add it under **Keys → Contacts**, and send you theirs to do the same.
3. Compare fingerprints (a short code like `NV8S QRRK VVZE 7K85`) in person or on a call. Both of you should see the same one. This is how you know the key you received is really theirs.

From then on, tick them under **Who can open it** when encrypting. Anyone holding one of the ticked keys can open the package. If you untick all of your own keys, Lyra warns you: you won't be able to open that package yourself.

## A package won't open

**No matching key** means none of the keys on this computer were used to lock it. Import the key it was locked with from **Keys → Transfer**, or ask whoever sent it to lock it for your public key.

**Keys unavailable** means Lyra couldn't read the credential store. See [[Troubleshooting]].