The Go implementation of the G3FC archiver is designed for simplicity, performance, and outstanding cross-platform support. Go excels at producing single, static binaries with no external runtime dependencies, making it incredibly easy to distribute the tool. The implementation uses a straightforward, procedural approach, with functions and data structures organized into logical sections within a single `main` package.

This guide explains how to use the core functions as if they were a library. To reuse this code, you would typically copy the necessary functions and structs into your own project or refactor them into a standalone package. For setup, please see the [[Getting Started (Installation & Dependencies)]] page.

-----

## Core Components

The logic in `g3fc.go` is organized into functional sections rather than distinct classes or modules:

  * **`CreateG3FCArchive`**: The primary function for creating new `.g3fc` archives. It orchestrates the entire process from file collection to writing the final archive.
  * **`ExtractArchive`**: A high-level function that handles the full extraction of an archive's contents to a specified directory.
  * **`ReadFileIndex`**: The core function for inspecting an archive. It reads and processes the metadata to return a list of all contained files.
  * **Helper Functions**: A collection of functions for low-level operations like `EncryptAESGCM`, `CreateFEC`, `SerializeIndex`, and `Crc32Compute`.
  * **Data Structures**: The `MainHeader`, `Footer`, `FileEntry`, and `Config` structs define the data model for the archive and its configuration.

-----

## API Usage & Examples

Here's how to use the key functions to programmatically create and interact with G3FC archives in Go.

### Creating an Archive

To create an archive, you initialize a `Config` struct, define your source paths, and pass them to the `CreateG3FCArchive` function.

  * **Function**: `func CreateG3FCArchive(outputFilePath string, sourcePaths []string, config Config) error`
  * **Description**: Gathers files from the `sourcePaths`, processes them according to the `config`, and writes the resulting `.g3fc` archive.
  * **Parameters**:
      * `outputFilePath`: The path for the new `.g3fc` archive file.
      * `sourcePaths`: A `slice` of `string`s, where each string is a path to a source file or directory.
      * `config`: A `Config` struct instance that specifies the password, compression level, FEC, and split size.
  * **Returns**: An `error` which is `nil` on success.

**Example**:

```go
package main

import (
    "fmt"
    "log"
)

// Assume the G3FC functions and structs are in the same package or imported.

func CreateMyArchive() {
    // 1. Define the archive creation configuration.
    config := Config{
        CompressionLevel:  10,
        GlobalCompression: true,
        ReadPassword:      "go-is-awesome-!@#",
        KDFIterations:     100000,
        FECLevel:          5, // 5% FEC
        SplitSize:         0, // No splitting
    }
    if config.ReadPassword != "" {
        config.EncryptionMode = 1
    }
    if config.FECLevel > 0 {
        config.FECScheme = 1
    }

    // 2. Define the source files and directories.
    sourcePaths := []string{
        "./path/to/my/document.txt",
        "./path/to/my/images_folder",
    }

    // 3. Call the function to create the archive.
    outputFile := "./my_go_archive.g3fc"
    err := CreateG3FCArchive(outputFile, sourcePaths, config)
    if err != nil {
        log.Fatalf("Failed to create archive: %v", err)
    }

    fmt.Println("Archive created successfully!")
}
```

### Reading an Archive's File Index

To inspect an archive's contents, use the `ReadFileIndex` function.

  * **Function**: `func ReadFileIndex(filePath, password string) ([]FileEntry, MainHeader, error)`
  * **Description**: Reads the archive's metadata and returns the full list of file entries along with the header information.
  * **Parameters**:
      * `filePath`: The path to the `.g3fc` archive.
      * `password`: The password for the archive; use an empty string (`""`) if not encrypted.
  * **Returns**:
      * `[]FileEntry`: A slice containing the metadata for every chunk in the archive.
      * `MainHeader`: The archive's header struct.
      * `error`: An error object, which is `nil` on success.

**Example**:

```go
package main

import (
    "fmt"
    "log"
)

func ListArchiveContents(archivePath, password string) {
    // 1. Call the function to read the index.
    fileIndex, header, err := ReadFileIndex(archivePath, password)
    if err != nil {
        log.Fatalf("Failed to read archive index: %v", err)
    }

    fmt.Printf("Archive created by: %s\n", string(header.CreatingSystem[:]))
    
    // To avoid listing every chunk of a split file, we can filter for unique paths.
    uniquePaths := make(map[string]bool)
    fmt.Println("Archive Contents:")
    for _, entry := range fileIndex {
        if _, exists := uniquePaths[entry.Path]; !exists {
            fmt.Printf("- Path: %s, Size: %d bytes\n", entry.Path, entry.UncompressedSize)
            uniquePaths[entry.Path] = true
        }
    }
}
```

### Extracting Files

The `ExtractArchive` function provides a high-level API to extract all contents of an archive at once.

  * **Function**: `func ExtractArchive(archivePath, destDir, password string) error`
  * **Description**: Orchestrates the entire extraction process, including reading the index, reassembling files from chunks, and writing them to the destination directory.
  * **Parameters**:
      * `archivePath`: The path to the main `.g3fc` file.
      * `destDir`: The root directory where files will be extracted.
      * `password`: The password for the archive.
  * **Returns**: An `error` which is `nil` on success.

**Example**:

```go
package main

import (
    "fmt"
    "log"
)

func ExtractMyArchive() {
    archivePath := "./my_go_archive.g3fc"
    destination := "./extracted_from_go"
    password := "go-is-awesome-!@#"

    // Call the high-level extraction function.
    err := ExtractArchive(archivePath, destination, password)
    if err != nil {
        log.Fatalf("Failed to extract archive: %v", err)
    }

    fmt.Println("Archive extracted successfully!")
}
```

