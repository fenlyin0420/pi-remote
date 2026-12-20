# Relay patches

`room-model-identity.patch` targets `jacobaraujo7/remote_pi` revision
`88d6508c960d61978a33ce9abb98635330445009`. It forwards the optional
`model_provider` and `model_id` pair through room announcements, snapshots and
updates. The relay keeps the pair together and clears it on a legacy name-only
model update so subscribers never associate the new selection with an old provider.

From the relay source checkout at that revision:

```sh
git apply /path/to/pi-remote/relay-patches/room-model-identity.patch
cargo test --locked --manifest-path relay/Cargo.toml
cargo build --release --locked --manifest-path relay/Cargo.toml
```

Older relays and apps remain compatible with the `model` display name. Provider
labels for room metadata require the updated Pi extension, relay and app.
