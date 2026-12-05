# emerpki

A .NET 8 solution for DecenKeep, a prototype encrypted backup and key-storage application built from SQLite, IPFS, AES-GCM, Kyber, and a Go immudb shim.

The original README describes the project as "Emercoin based PKI using sqlite, merkle trees & ipfs".

## What it does

The solution contains five .NET projects and one Go module:

- `DecenKeep` is a console application. `Program.cs` accepts `--debug` and `--testnet` and prints a notice for each; the call to the interactive menu is commented out with a `TO-DO implement application features` note.
- `Menu.cs` defines a ten-item menu for creating a backup directory, adding, removing, and listing files, pinning files to IPFS, listing pins, encrypting a secret, posting a secret and database CID to Emercoin, help, and exit. The individual menu handlers currently print a message and return.
- `AesCryptoService` implements AES-256-GCM with BouncyCastle, including nonce and AAD handling and file encryption/decryption.
- `KyberCryptoServices` generates Kyber1024 key pairs, encapsulates a shared secret to derive an AES key, and decrypts with the private key.
- `UserSecretService` hashes and verifies user secrets with BCrypt.
- `FileService` implements the `IFileService` interface, but every method throws `NotImplementedException`.
- `Interfaces.cs` also defines database, wallet, blockchain, Trezor, and cost-estimation interfaces. No database, wallet, blockchain, or Trezor implementation is present.
- `IPFSNodeLibrary` is an HTTP client for the IPFS API endpoints `api/v0/add`, `api/v0/cat`, `api/v0/pin/add`, and `api/v0/files/rm`. It returns the response, success flag, and response JSON keys.
- `CustomGenerators` contains FsCheck generators for byte arrays of length 1-100 and for IPFS-like CIDs (`Qm` followed by 46-48 base58 characters).
- `GeneratorTesting` and `Testing` contain FsCheck and xUnit property tests for the generators, AES service, Kyber service, user secrets, and IPFS service.
- `go-immudb` is a cgo shared-library wrapper around the immudb Go client. It exports `InitImmuClient`, `Set`, and `Get` for C callers, and includes `lib/immudb.h` and a prebuilt `lib/immudb.so`.

## Layout

```text
emerpki/
  emerpki.sln
  DecenKeep/            console application, crypto services, menu
  IPFSNodeLibrary/      IPFS HTTP client
  CustomGenerators/     F# FsCheck generators
  GeneratorTesting/     F# generator test runner
  Testing/              xUnit/FsCheck tests
  go-immudb/            Go cgo wrapper for immudb
.github/workflows/dotnet.yml
```

## Requirements

- .NET 8 SDK for all .NET projects (`net8.0` in every project file)
- Go 1.18 and CGO for `go-immudb`
- An accessible IPFS HTTP API endpoint for live IPFS calls; the tests use a mocked `HttpClient`
- NuGet packages restored from the project files, including BouncyCastle.Cryptography 2.4.0, BCrypt.Net-Next 4.0.3, System.Data.SQLite.Core 1.0.118, FsCheck 3.0.0-rc3, xUnit 2.8.1, and Moq 4.20.70

## Build / Run

```sh
dotnet build emerpki/emerpki.sln
dotnet run --project emerpki/DecenKeep/DecenKeep.csproj
```

Running `DecenKeep` currently prints only the optional debug/testnet notices; the menu is not started.

## Tests

```sh
dotnet run --project emerpki/GeneratorTesting/GeneratorTesting.fsproj
dotnet test emerpki/Testing/Testing.csproj
```

The CI workflow in `.github/workflows/dotnet.yml` restores each project, runs the `GeneratorTesting` runner with `dotnet run`, then runs `dotnet test --no-build --configuration Release` in `Testing`.

## Status / Notes

- The application is incomplete. The console menu is disabled, `FileService` methods throw, and no implementation of `IDatabaseService`, `IWalletService`, `IBlockchainService`, or `ITrezorService` exists.
- System.Data.SQLite.Core is referenced by `DecenKeep`, but no SQLite database service is implemented in the repository.
- No Merkle tree code is present, despite the original README's description.
- No LICENSE or COPYING file is present in the repository.
