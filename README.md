# DevOps Case Files / Volume 1

Practice 15 Linux incidents at your own pace. The first setup downloads dependencies. Once provisioned, the cases run locally without a network connection.

## Choose a download

Open [release v0.4.0](https://github.com/miedzinskijakub/devops-case-files-downloads/releases/tag/v0.4.0). Choose the Reader Kit ZIP for the guides and installer together, or the tar.gz and matching .sha256 file if you already have the guides. Skip the automatically generated source archives.

## Start safely

Use a dedicated, disposable Ubuntu Server 26.04 LTS x86-64 VM. Start with 2 vCPUs, 2 GiB RAM and 20 GiB disk. Use a standard Ubuntu installation and an ordinary account. Keep personal files and shared folders out. The tested guest used KVM. No certification is claimed for other providers.

1. Extract the Reader Kit ZIP if selected. Transfer the tar.gz and .sha256 files to the guest.
2. Follow [installation and checksums](docs/install.md) from the Ubuntu console. Run the installer as the ordinary user.
3. Run dcf doctor --offline and dcf progress. Follow [your first case](docs/case-workflow.md).
4. See [diagnostic cards](docs/lab-behavior.md) for clues or [technical reference](docs/technical-reference.md) for recovery.

Before reporting an issue, remove personal paths, account names and credentials. Include the DCF version, case ID, last successful step and the exact redacted error.

## License

[DevOps Case Files License v1.0](LICENSE) permits free individual study,
private adaptations and short attributed reviews. No book purchase is required.
Organized teaching, including free classes, corporate training, hosting and
redistribution require separate permission unless allowed by law.
For an inquiry, open a GitHub issue titled Training permission with the course
type and approximate group size only. Do not post personal details or contracts.
See [scope](RELEASE-SCOPE.md) and [third-party notices](THIRD-PARTY-NOTICES.md).
