Welcome to the auth_signers wiki!

### Usage 
Using hmac hs256 protocol
```bash
export SECRET=myweaksecret
cargo run --bin hs256_signer --release
```

Using RSA rs256 protocol
```bash
export PUBLIC_KEY=<YOUR-PUBLIC-KEY>
export PRIVATE_KEY=<YOUR-PRIVATE-KEY> 
cargo run --bin rs256_signer --release
```

