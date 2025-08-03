The Python implementation is designed for flexibility and ease of use, making it ideal for scripting, automation, and integration into larger Python-based applications. It is structured into classes that encapsulate the core logic for writing and reading archives.

This guide focuses on how to use the classes and functions as a library. For setup and dependency information, please see the [[Getting Started (Installation & Dependencies)]] page.

-----

## Core Components

The script `g3fc.py` is organized into several key components:

  * **`G3FCWriter`**: A class responsible for creating `.g3fc` archives. It is initialized with a configuration dictionary that controls all aspects of the creation process.
  * **`G3FCReader`**: A class for reading archive metadata. It is initialized with the path to an archive and a password (if required).
  * **`G3FCCommands`**: A higher-level convenience class that wraps a `G3FCReader` instance to provide straightforward methods for common operations like listing files and extracting single items.
  * **Helper Functions**: A collection of standalone functions (e.g., `encrypt_aes_gcm`, `serialize_index`) that perform the low-level operations like encryption, serialization, and checksumming.
  * **`Constants`**: A class that holds all the format's constant values, such as magic numbers and header sizes.

-----

## API Usage & Examples

Here's how to use the key classes and functions to programmatically create and read G3FC archives.

### Creating an Archive

To create an archive, you first define a configuration `dict`, instantiate the `G3FCWriter` with it, and then call the `create_g3fc_archive` method.

  * **Method**: `G3FCWriter.create_g3fc_archive(self, output_path: str, source_files: list)`
  * **Description**: Gathers the source files and builds a `.g3fc` archive based on the configuration provided during the writer's initialization.
  * **Parameters**:
      * `output_path`: The full path for the new `.g3fc` archive file.
      * `source_files`: A `list` of `tuples`, where each tuple is `(full_path_on_disk, relative_path_in_archive)`.

**Example**:

```python
import os
from g3fc import G3FCWriter, parse_split_size

def create_my_archive():
    # 1. Define the archive creation configuration.
    config = {
        'compression_level': 10,
        'global_compression': True,
        'encryption_mode': 1,  # 1 for password enabled
        'read_password': "super_secret_password",
        'kdf_iterations': 100000,
        'fec_level': 10,  # 10% Forward Error Correction
        'split_size': parse_split_size("2GB") # Split into 2GB chunks
    }

    # 2. Instantiate the writer with the configuration.
    writer = G3FCWriter(config)

    # 3. Define the list of files to add.
    #    Format: (Full path to the source file, Desired path inside the archive)
    files_to_add = [
        (r"C:\Users\user\file.txt", "documents/file.txt"),
        (r"C:\Users\user\image.png", "images/photo.png")
    ]
    
    # Ensure source files exist before proceeding
    files_to_add = [f for f in files_to_add if os.path.exists(f[0])]

    # 4. Call the writer to create the archive.
    try:
        writer.create_g3fc_archive(r"C:\archives\my_archive.g3fc", files_to_add)
        print("Archive created successfully!")
    except Exception as e:
        print(f"An error occurred: {e}")

# To run the example:
# create_my_archive()
```

### Reading an Archive's File Index

To inspect an archive, you instantiate `G3FCReader` and call its `read_file_index` method.

  * **Method**: `G3FCReader.read_file_index(self) -> list`
  * **Description**: Reads the archive's header and footer, finds the file index, decrypts/decompresses it, and returns the list of file entries.
  * **Returns**: A `list` of `dict` objects, where each dictionary represents a file chunk's metadata.

**Example**:

```python
from g3fc import G3FCReader, G3FCCommands

def list_archive_contents(archive_path, password=""):
    try:
        # 1. Instantiate the reader.
        reader = G3FCReader(archive_path, password)
        
        # 2. Read the file index.
        # Note: The index contains all chunks. For a logical file list,
        # it's easier to use the G3FCCommands helper class.
        commands = G3FCCommands(reader)
        logical_files = commands._get_logical_files()

        print(f"Found {len(logical_files)} logical files in the archive:")
        for entry in logical_files:
            print(f"- Path: {entry.get('path')}, Size: {entry.get('uncompressed_size')} bytes")

    except Exception as e:
        print(f"An error occurred: {e}")

# To run the example:
# list_archive_contents(r"C:\archives\my_archive.g3fc", "super_secret_password")
```

### Extracting Files

The easiest way to extract files is to use the `G3FCCommands` class, which wraps the reader and handles the complexities of file reassembly.

  * **Method**: `G3FCCommands.extract_single_file(self, file_path_in_archive: str, destination_dir: str)`
  * **Description**: Finds all chunks related to a specific logical file path within the archive, reassembles them, and writes the final file to the destination directory.
  * **Parameters**:
      * `file_path_in_archive`: The exact path of the file inside the archive (e.g., `"documents/file.txt"`).
      * `destination_dir`: The directory on disk where the file will be extracted.

**Example**:

```python
from g3fc import G3FCReader, G3FCCommands

def extract_all_files(archive_path, output_dir, password=""):
    try:
        # 1. Instantiate the reader and commands helper.
        reader = G3FCReader(archive_path, password)
        commands = G3FCCommands(reader)

        # 2. Get the list of all logical files in the archive.
        logical_files = commands._get_logical_files()
        print(f"Found {len(logical_files)} files to extract.")

        # 3. Loop through the logical files and extract each one.
        for file_entry in logical_files:
            file_path = file_entry['path']
            print(f"Extracting: {file_path}")
            commands.extract_single_file(file_path, output_dir)
        
        print("Extraction complete.")

    except Exception as e:
        print(f"An error occurred: {e}")

# To run the example:
# extract_all_files(r"C:\archives\my_archive.g3fc", r"C:\extracted_files", "super_secret_password")
```

