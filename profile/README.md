<p align="center">
  <img src="banner.svg" alt="qoima: air-gapped Bitcoin signer and encrypted vault" width="100%">
</p>

qoima is an air-gapped Bitcoin signer and encrypted vault for a $5 RP2350
board. Its cryptography is written here from the specifications, with no
runtime dependencies, and tested against libsecp256k1, RustCrypto,
rust-bitcoin and Bitcoin Core.

| Repository | What it is |
| --- | --- |
| [**qoima**](https://github.com/qoima-wallet/qoima) | The signer: own cryptography, Bitcoin layer, PSBT review and signing, encrypted vault, QR transport |
| [**tlog-rs**](https://github.com/qoima-wallet/tlog-rs) | Transparency log client in Rust: RFC 6962 proofs, C2SP signed checkpoints, witness cosignatures. Planned to log qoima firmware releases |

Status: pre-release. An independent security audit is planned before qoima 1.0.
Security problems: use private vulnerability reporting in the repository concerned.
