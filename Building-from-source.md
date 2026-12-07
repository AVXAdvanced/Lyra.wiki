You need [Rust](https://rustup.rs) 1.85 or later (the 2024 edition). The latest stable is best.

```bash
git clone https://github.com/AVXAdvanced/Lyra.git
```

```bash
cd Lyra
```

```bash
cargo run --release
```

Dependencies are optimised even in debug builds, because scrypt and ChaCha20 crawl without it. The first build takes a while; later ones don't.

## Linux

You need Slint's [Linux build dependencies](https://docs.slint.dev/latest/docs/slint/guide/platforms/desktop/) and, for [[Keys]] and [[History]], a running Secret Service provider such as GNOME Keyring or KWallet.

## macOS

`cargo run` starts Lyra from a throwaway app bundle at `target/<profile>/Lyra.app`, so it's called "Lyra" in the menu bar and Dock. To make a bundle you can keep:

```bash
cargo build --release && scripts/macos-bundle.sh target/release/lyra
```

For a disk image like the official ones (a universal binary for Intel and Apple Silicon):

```bash
rustup target add x86_64-apple-darwin aarch64-apple-darwin
```

```bash
scripts/macos-dmg.sh
```

That writes `target/release/Lyra-<version>.dmg`. It drives Finder to lay out the window, so the first run asks whether your terminal may control Finder.

## Tests

```bash
cargo test
```

`tests/roundtrip.rs` and `tests/keys.rs` encrypt and decrypt real files: byte-for-byte round trips, wrong passwords and keys, tampered and truncated packages, malicious symlinks, and that nothing is ever overwritten or left behind. There are unit tests for History, the key list, update manifests and update installs, and one that checks [Languages.md](https://github.com/AVXAdvanced/Lyra/blob/main/Languages.md) against the translation files in `lang/`.

## Screenshot tour

A debug build can step through every screen and save a screenshot of each:

```bash
LYRA_TOUR=./tour cargo run
```

The tour makes its own sample files and uses a throwaway history key, so your real history and keychain aren't touched. Screenshots land in `./tour` as `.bmp` files.

## Using the core as a library

The encryption code is a library crate with no UI dependencies: `encrypt_paths`, `decrypt_package`, `check_unlock` and friends. See [Using the core as a Rust library](https://github.com/AVXAdvanced/Lyra#using-the-core-as-a-rust-library) in the README.

## Releases

Releases are built and signed with `scripts/release.sh`, which needs the developer's release key. See [Releases](https://github.com/AVXAdvanced/Lyra#releases) in the README.