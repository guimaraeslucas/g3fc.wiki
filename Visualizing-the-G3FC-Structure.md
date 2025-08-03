Understanding how the different parts of a G3FC archive fit together is key to appreciating its design. This page provides text-based diagrams to illustrate the two primary layouts: a standard, single-file archive and a multi-file split archive.

-----

## 1\. The Non-Split Archive

This is the most common layout, where all metadata and file content are stored within a single `.g3fc` file. It is a self-contained package ideal for most use cases.

The file is written sequentially, but the design allows for efficient reading by starting from the end.

```
 A single "archive.g3fc" file
+------------------------------------------------------+
| Main Header (331 bytes)                              |
| - Magic number, version, offsets, flags, etc.        |
+------------------------------------------------------+
| File Index                                           |
| - The "table of contents" for all files.             |
| - Compressed (Zstd) and optionally Encrypted (AES).  |
+------------------------------------------------------+
| File Data Block                                      |
| - All file contents are concatenated here.           |
| - Can be globally compressed and/or encrypted.       |
+------------------------------------------------------+
| Data FEC Block (Optional)                            |
| - Reed-Solomon parity data for the File Data Block.  |
| - Allows for recovery from data corruption.          |
+------------------------------------------------------+
| Metadata FEC Block                                   |
| - Reed-Solomon parity for the Header and UNCOMPRESSED|
|   File Index. Critical for recovering a damaged index|
+------------------------------------------------------+
| Footer (40 bytes)                                    |
| - The key to fast reading. Contains magic number and |
|   pointers directly to the File Index.               |
+------------------------------------------------------+
```

  * **Reading Process**: A G3FC-compatible tool reads the last 40 bytes to find the **Footer**. The footer tells it exactly where the **File Index** is, allowing it to skip over the potentially massive **File Data Block**.
  * **Integrity**: Checksums in the Header, Footer, and each File Index entry ensure data integrity. The optional FEC blocks provide an even higher level of resilience.

-----

## 2\. The Split Archive

For extremely large archives, G3FC supports splitting the data across multiple files. This consists of one main metadata file (`.g3fc`) and one or more data block files (`.g3fc0`, `.g3fc1`, etc.).

### The Main Index File (`archive.g3fc`)

The main file acts as the map or index for the entire collection. It does **not** contain any of the original file content.

```
 The main "archive.g3fc" index file
+------------------------------------------------------+
| Main Header (331 bytes)                              |
| - Flags indicate the archive is split.               |
| - FEC Data Offset/Length are zero.                   |
+------------------------------------------------------+
| File Index                                           |
| - Contains entries pointing to external block files. |
| - e.g., "image.jpg" is in "archive.g3fc1" at offset X|
+------------------------------------------------------+
| Metadata FEC Block                                   |
| - Protects the Header and uncompressed File Index.   |
+------------------------------------------------------+
| Footer (40 bytes)                                    |
| - Points to the File Index within this file.         |
+------------------------------------------------------+
```

### The Data Block Files (`archive.g3fc<n>`)

The data block files are simple, "dumb" containers for the raw data chunks. They have no G3FC header or footer.

```
 A data block file, e.g., "archive.g3fc0"
+------------------------------------------------------+
|                                                      |
|   Chunked File Data                                  |
|   (Globally Compressed and/or Encrypted)             |
|                                                      |
+------------------------------------------------------+
```

  * **Reading Process**: A tool reads the main `.g3fc` file first to get the file catalog from the **File Index**. When a user wants to extract a specific file, the index entry tells the tool which data block file (`.g3fc<n>`) to open and the exact offset and size of the data chunk to read from it.
  * **Benefit**: This allows for managing terabyte-scale archives without needing a single, massive file on disk. It also makes transferring large archives more manageable.

-----
