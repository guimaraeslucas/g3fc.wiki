To help developers implement or understand the G3FC format, this page provides a high-level, step-by-step logical flow for the two most common operations: creating a new archive and extracting files from an existing one.

-----

## 1\. Creating an Archive (`create`)

The creation process is a pipeline that gathers source files, processes their data, builds a metadata catalog (the File Index), and wraps everything in the G3FC structure. Optional steps like encryption and FEC are applied at specific stages.

```
[ Start: 'create' command is issued ]
           |
           V
( 1. Collect all source files and directories from input paths )
           |
           V
( 2. Initialize an empty [File Index] list and an empty <File Data Block> stream )
           |
           V
< For each file in the source list >
           |
           |----->( A. Read the file's content and metadata (timestamps, permissions) )
           |
           |----->( B. Compute CRC-32 checksum of the UNCOMPRESSED file data )
           |
           |----->( C. Is Global Compression DISABLED? )---[Yes]--->( Compress this single file's data (Zstd) )
           |                                                                 |
           |-----------------------------------------------------------------'
           |
           |----->( D. Append the processed file data to the main <File Data Block> stream )
           |
           |----->( E. Create a FileEntry object with metadata, checksum, and its offset/size in the data stream )
           |
           |----->( F. Add the new FileEntry to the [File Index] list )
           |
< Loop until all files are processed >
           |
           V
( 3. Is Archive Splitting enabled? )---[Yes]--->( Go to specialized Split Archive logic* )
           |
         [No]
           |
           V
( 4. Is Global Compression ENABLED? )---[Yes]--->( Compress the entire <File Data Block> stream )
           |
           V
( 5. Is Encryption ENABLED? )---[Yes]--->( Derive key from password and Encrypt the <File Data Block> )
           |
           V
( 6. Serialize the [File Index] to CBOR format )
           |
           V
( 7. Compress the serialized CBOR index (Zstd) )
           |
           V
( 8. Is Encryption ENABLED? )---[Yes]--->( Encrypt the compressed index )
           |
           V
( 9. Is FEC ENABLED? )---[Yes]--->( Generate Data FEC from the final <File Data Block> )
           |                      |----->( Generate Metadata FEC from Header + UNCOMPRESSED index )
           |
           V
( 10. Construct the Main Header and Footer, calculating all final offsets and checksums )
           |
           V
( 11. Write all blocks to the output .g3fc file in the correct order: )
(    Header -> Index -> Data -> Data FEC -> Metadata FEC -> Footer    )
           |
           V
[ End ]
```

*\*The Split Archive logic chunks the data into separate files before creating the final index file.*

-----

## 2\. Extracting Files (`extract`)

The extraction process is designed to be efficient. It starts by reading the end of the file to find the index, allowing it to quickly access file metadata without reading the entire archive's content.

```
[ Start: 'extract' command is issued ]
           |
           V
( 1. Read the last 40 bytes of the .g3fc file to get the <Footer> )
           |
           V
( 2. Validate the Footer's magic number ('G3CE') and checksum )
           |
           V
( 3. From the Footer, get the offset and length of the [File Index] )
           |
           V
( 4. Read the first 331 bytes of the file to get the <Header> )
           |
           V
( 5. Seek to the File Index offset and read the entire block )
           |
           V
( 6. Is Encryption ENABLED (per Header)? )---[Yes]--->( Derive key and Decrypt the [File Index] block )
           |
           V
( 7. Decompress the [File Index] block (Zstd) )
           |
           V
( 8. Deserialize the index from CBOR into a list of FileEntry objects )
           |
           V
< For each file/chunk group to be extracted >
           |
           |----->( A. Identify the data block location (is it in this file or a separate .g3fc<n> file?) )
           |
           |----->( B. Read the required <Data Block(s)> from disk )
           |
           |----->( C. Is Encryption ENABLED? )---[Yes]--->( Decrypt the <Data Block(s)> )
           |
           |----->( D. Is Global Compression ENABLED? )---[Yes]--->( Decompress the <Data Block(s)> )
           |
           |----->( E. Reassemble the file's final data from one or more chunks within the block(s) )
           |
           |----->( F. Was Per-File Compression used? )---[Yes]--->( Decompress the reassembled file data )
           |
           |----->( G. Verify the CRC-32 checksum of the final data against the FileEntry checksum )
           |
           |----->( H. Write the final, verified file data to the destination directory )
           |
< Loop until all requested files are extracted >
           |
           V
[ End ]
```

-----