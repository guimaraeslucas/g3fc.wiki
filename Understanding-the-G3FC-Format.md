This document provides a high-level overview of the G3FC file structure. It is designed to be a more accessible companion to the full technical specification. For complete, byte-level details, please refer to the official specification documents linked at the bottom of this page.

The core design philosophy of G3FC is to create a robust, secure, and efficient container. It achieves this with a well-defined structure that allows for quick indexing, strong integrity checks, and optional data recovery. A key feature is the **Footer**, which is located at the end of the main file and acts as a map, allowing tools to find the file catalog (the **File Index**) instantly without reading the entire archive.

***

## The Components of a G3FC Archive

A G3FC archive is composed of several distinct blocks, each serving a specific purpose.

### 1. Main Header
This is a fixed-size block (331 bytes) at the very beginning of the main `.g3fc` file. It acts as the archive's business card, providing essential information at a glance. It is **never** compressed or encrypted.

Key information stored in the header includes:
* **Magic Number**: The bytes `G3FC` to identify the file type.
* **Format Version**: The version of the specification the archive adheres to (e.g., 1.0).
* **Unique ID**: A 16-byte UUID that uniquely identifies this specific archive container.
* **Timestamps**: When the archive was created and last modified.
* **Flags**: Critical boolean flags indicating if the archive uses `global_compression`, `encryption`, or `Forward Error Correction (FEC)`.
* **Index Location**: The exact byte offset and length of the File Index.
* **Salts & KDF Iterations**: For securely deriving encryption keys from a password.
* **Header Checksum**: A CRC-32 checksum to verify the integrity of the header itself.

### 2. File Index
The File Index is the archive's table of contents. It contains a complete list of every file and directory stored within the container.

* **Format**: The index is serialized as a **CBOR** (Concise Binary Object Representation) array. Each element in the array is a map that describes a single file or chunk.
* **Processing**: This CBOR data is first compressed with **Zstandard** and then, if a password is used, encrypted with **AES-256-GCM**.

Each file entry in the index contains metadata such as:
* `path`: The full, relative path of the file (e.g., `documents/report.docx`).
* `uncompressed_size`: The original size of the file, crucial for preventing decompression bomb attacks.
* `checksum`: A CRC-32 checksum of the original, uncompressed file data for integrity checks.
* `data_offset` and `data_size`: The location and size of the file's data within a data block.
* `chunk_group_id`, `chunk_index`, `total_chunks`: Information used to reassemble files that have been split across multiple data blocks.

### 3. Data Block(s)
This is where the actual content of your files is stored. The structure depends on whether the archive is split.

* **Single-File Archive**: All file data is concatenated into one large data block. This entire block can be compressed and/or encrypted based on the flags in the header.
* **Split Archive**: If the archive is split (e.g., into 100MB parts), the data is written to separate data block files (e.g., `archive.g3fc0`, `archive.g3fc1`, etc.). Each block file is its own self-contained chunk of compressed and/or encrypted data.

### 4. Forward Error Correction (FEC) Blocks (Optional)
G3FC can include parity data using **Reed-Solomon** codes to repair the archive if it becomes corrupted. This is an optional feature.

* **Data FEC Block**: A block of parity data calculated from the main Data Block. It can be used to reconstruct damaged parts of the file content. This is **not** used in split archives.
* **Metadata FEC Block**: A critical FEC block that protects the **Main Header** and the **uncompressed File Index**. Its presence allows for the recovery of the entire file listing even if the header or index sections of the file are corrupted.

### 5. Footer
This is a small, fixed-size block (40 bytes) at the **very end** of the main `.g3fc` file. Its existence is the key to the format's efficiency with large files.

By reading only the last 40 bytes, a program can immediately find:
* **Footer Magic**: The bytes `G3CE` (G3 Container End) to confirm a valid footer.
* **Footer Checksum**: A CRC-32 checksum to verify the footer itself is not corrupt.
* **Index Pointers**: The offset and length of the **File Index** and the **Metadata FEC Block**.

This allows a program to jump directly to the File Index to list contents without ever needing to read through potentially gigabytes of file data.

***

## Full Technical Specification

This page is only a summary. For a definitive, byte-by-byte breakdown of the format, please consult the official specification documents, which are the ultimate source of truth for implementation.

* [**[HTML Specification](https://g3pix.com.br/g3fc/g3fc_file_format_specification.html)**](https://g3pix.com.br/g3fc/g3fc_file_format_specification.html)
* [**[PDF Specification](https://g3pix.com.br/g3fc/g3fc_file_format_specification.pdf)**](https://g3pix.com.br/g3fc/g3fc_file_format_specification.pdf)
* [**[XML Specification](https://g3pix.com.br/g3fc/g3fc_file_format_specification.xml)**](https://g3pix.com.br/g3fc/g3fc_file_format_specification.xml)
* [**[TXT Specification](https://g3pix.com.br/g3fc/g3fc_file_format_specification.txt)**](https://g3pix.com.br/g3fc/g3fc_file_format_specification.txt)

***

### [[Home]] < Previous | Next > [[Visualizing the G3FC Structure]]