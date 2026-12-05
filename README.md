# cuprate-cryptonight-mirror

Mirror of [`cuprate-cryptonight`](https://github.com/Cuprate/cuprate/tree/main/cryptonight),
Cuprate's Rust implementation of Monero's CryptoNight hash functions (v0, v1,
v2 and R).

`cuprate-cryptonight` on crates.io is a placeholder. This crate publishes the
source from Cuprate at
[`b6a0302c`](https://github.com/Cuprate/cuprate/tree/b6a0302c8189187c7b85059c81086858bd4e4352/cryptonight)
so that crates depending on it can be published. `src/` is unchanged. Use the
Cuprate crate once it is available.

## Usage

The library keeps the name `cuprate_cryptonight`.

```toml
[dependencies]
cuprate-cryptonight = { package = "cuprate-cryptonight-mirror", version = "0.1.0" }
```

```rust
let hash = cuprate_cryptonight::cryptonight_hash_v0(b"data");
```

## License

MIT, as upstream. See [LICENSE](LICENSE).
