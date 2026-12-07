A `.lyra` file is a 5-byte header followed by a standard [age](https://age-encryption.org) file, and inside that is an ordinary tar archive. If Lyra ever disappears, your packages can still be opened with the age command-line tool.

```text
+--------+---------+----------------------------------------------+
| "LYRA" | version | age encrypted stream                         |
| 4 B    | 1 B     |   └─ plaintext: a tar archive of the inputs  |
+--------+---------+----------------------------------------------+
```

| Version byte | Locked with |
| --- | --- |
| 1 | a password (age scrypt) |
| 2 | one or more keys (age ML-KEM-768 + X25519) |

## Password packages

Install [age](https://github.com/FiloSottile/age) (1.3 or later for key packages), then:

```bash
tail -c +6 photos.lyra | age -d | tar -x
```

`tail -c +6` skips the header. age asks for the password.

## Key packages

Save the key's recovery key (`AGE-SECRET-KEY-PQ-1…`, from **Keys → Your keys → Recovery key…**) in a file, say `key.txt`, then:

```bash
tail -c +6 photos.lyra | age -d -i key.txt | tar -x
```

Delete `key.txt` afterwards.

> [!CAUTION]
> Lyra refuses packages containing symlinks, devices or paths that escape the destination, and never overwrites anything. `tar` does neither: it will follow those entries and overwrite existing files. Only do this in an empty folder, with packages you trust.

## What isn't hidden

File names, sizes and contents are all inside the encrypted part. The size of the package itself isn't, so anyone who can see the file can estimate roughly how much is in it.