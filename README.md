# Proof of War on-chain programs

Source of the on-chain programs used by [Proof of War](https://proofofwar.fun), published so anyone can
check that the deployed code matches it. The game, server and tools live in a private repository.

| Program | Cluster | Address | Source |
| --- | --- | --- | --- |
| Proof of War Shop (`pow_commerce`) | Mainnet | `PoWxc8zHf3EqhHQSurazeRj3DMJFbGaiP4TqaATShop` | [`Onchain/pinocchio/pow_commerce`](Onchain/pinocchio/pow_commerce) |
| Proof of War Shop (`pow_commerce`) | Devnet | `6KMiEY8LTn1Z9UB7JCXTPWNtCCi5d8Dy3XRrj7YysXdb` | same |

`pow_commerce` is a [Pinocchio](https://github.com/anza-xyz/pinocchio) program. It depends on two crates in
this repo: [`pow_kit`](Onchain/pinocchio/pow_kit) (entrypoint, account checks, CPI, logs) and
[`commerce_core`](Onchain/commerce_core) (pricing and purchase rules, tested off-chain).
The shop's README lists every instruction and the account layouts.

## Verify the mainnet build

The mainnet binary is reproducible with the Solana Foundation's verifiable-build image:

```bash
solana-verify verify-from-repo https://github.com/YEET-ORG/proofofwar-programs \
  --program-id PoWxc8zHf3EqhHQSurazeRj3DMJFbGaiP4TqaATShop \
  --workspace-path Onchain/pinocchio/pow_commerce --library-name pow_commerce \
  --base-image solanafoundation/solana-verifiable-build:4.3.0 \
  --arch v3 --cargo-build-sbf-args="--tools-version v1.58" -u mainnet-beta
```

Expected executable hash (`solana-verify get-program-hash -u mainnet-beta PoWxc8zHf3EqhHQSurazeRj3DMJFbGaiP4TqaATShop`):
`81ab28848822385fca0729b82ffa52be12dc5ddd72e323a6822916648afedd7c` (46,792-byte SBPF v3 ELF, platform-tools v1.58).

## Security

See [SECURITY.md](SECURITY.md). The Explorer also shows the program's security.txt (Program Metadata).

## License

No license is granted. The source is published for review and build verification only; all rights reserved.
