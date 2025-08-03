
This guide provides the necessary steps to set up the development environment and install the required dependencies for each language implementation of the G3FC Archiver.

The first step for any language is to clone the repository:
`git clone https://github.com/guimaraeslucas/g3fc.git`

After cloning, navigate to the specific language directory (e.g., `cd g3fc/rust`) and follow the instructions below.

-----

## Rust

The Rust implementation is built using Cargo, Rust's official package manager, which handles the fetching and compilation of all dependencies automatically.

**Prerequisites**:

  * The Rust toolchain (including `rustc` and `cargo`). You can install it from [[rust-lang.org](https://www.rust-lang.org/tools/install)](https://www.rust-lang.org/tools/install).

**Building the Project**:
From the `rust/` directory, run the following command to compile an optimized, release-ready executable:

```
cargo build --release
```

The binary will be located at `target/release/g3fc-rust`.

**Dependencies (`Cargo.toml`)**:
Cargo reads the `[dependencies]` section of the `Cargo.toml` file to manage the project. Here are the key dependencies and their roles:

| Crate                 | Role                                                            |
| --------------------- | --------------------------------------------------------------- |
| `clap`                | Powerful command-line argument parsing.            |
| `anyhow`              | Flexible error handling.                           |
| `zstd`                | Zstandard compression and decompression.             |
| `serde` / `serde_cbor`| Framework for serializing/deserializing the CBOR File Index. |
| `aes-gcm`             | AES-256-GCM authenticated encryption.                |
| `pbkdf2` / `sha2`     | Password-based key derivation (PBKDF2-HMAC-SHA256). |
| `reed-solomon-erasure`| Forward Error Correction (FEC) using Reed-Solomon codes.|
| `crc32fast`           | Fast CRC-32 checksum computation.                  |
| `uuid`                | Generation of unique identifiers for archives and files. |
| `chrono`              | Date and time handling for timestamps.             |
| `byteorder`           | Reading/writing integers with specific endianness. |
| `walkdir`             | Recursively iterating through directories.         |

-----

## C\#

The C\# implementation is a .NET project and relies on NuGet for package management.

**Prerequisites**:

  * The .NET SDK (Version 9.0 or later, as specified in the source). You can download it from the [[official .NET website](https://dotnet.microsoft.com/download)](https://dotnet.microsoft.com/download).

**Restoring Dependencies and Building**:
From the `csharp/` directory, the .NET CLI will handle restoring packages and building the project.

```
# Build the project in Release configuration
dotnet build -c Release
```

**Dependencies (NuGet Packages)**:
You can add these packages manually if needed using `dotnet add package <PackageName>`.

| Package                 | Role                                                            |
| ----------------------- | --------------------------------------------------------------- |
| `ZstdSharp.Port`        | Zstandard compression and decompression.              |
| `Witteborn.ReedSolomon` | Forward Error Correction (FEC) using Reed-Solomon codes. |
| `System.Formats.Cbor`   | Built-in library for handling CBOR serialization. Used for the File Index. |
| `System.Text.Json`      | Used for the `info` command to export metadata as a JSON file. |

-----

## Python

The Python implementation uses `pip` to manage its dependencies.

**Prerequisites**:

  * Python 3 (3.8 or newer is recommended).
  * `pip`, the Python package installer.

**Installing Dependencies**:
From the `python/` directory, you can install all required libraries with a single command:

```
pip install -r requirements.txt 
# Or manually:
pip install zstandard cbor2 cryptography reedsolo
```

**Dependencies**:
Here are the libraries required and their functions:

| Library        | Role                                                            |
| -------------- | --------------------------------------------------------------- |
| `zstandard`    | Zstandard compression and decompression.              |
| `cbor2`        | CBOR serialization/deserialization for the File Index. |
| `cryptography` | Provides high-level recipes for AES-GCM and PBKDF2.   |
| `reedsolo`     | Reed-Solomon encoding for Forward Error Correction (FEC). |

-----

## Go

The Go implementation uses Go Modules to manage its dependencies. They will be downloaded automatically when you build the project.

**Prerequisites**:

  * The Go programming language toolchain. You can install it from the [[official Go website](https://go.dev/dl/)](https://go.dev/dl/).

**Building the Project**:
From the `golang/` directory, run the build command:

```
go build -o g3fc-go .
```

**Dependencies (Go Modules)**:
The `go build` command will automatically fetch these, but they are listed here for clarity.

| Package                             | Role                                                            |
| ----------------------------------- | --------------------------------------------------------------- |
| `github.com/klauspost/compress/zstd`| High-performance Zstandard compression.               |
| `github.com/fxamacker/cbor/v2`      | CBOR serialization/deserialization for the File Index. |
| `github.com/klauspost/reedsolomon`  | High-performance Reed-Solomon codes for FEC.          |
| `github.com/google/uuid`            | Generation of unique identifiers.                     |
| `golang.org/x/crypto/pbkdf2`        | Password-based key derivation (PBKDF2).               |

