All G3FC implementations can be controlled from the command line. The tools share a consistent set of commands and options, making it easy to switch between them.

The general syntax is:
`executable <command> [options] [arguments...]`

The name of the `executable` will vary based on the implementation:
* **Rust**: `g3fc_rust` (linux) or `g3fc_rust.exe`
* **C#**: `g3fc.exe` (or run with `dotnet G3FC.dll`)
* **Python**: `python g3fc.py`
* **Go**: `g3fc-go` or `g3fc-go.exe`

***

## Available Commands

Here is a summary of the primary commands available in the G3FC tool.

* **`create` (alias: `c`)**: Bundles files and folders into a new `.g3fc` archive.
* **`extract` (alias: `x`)**: Extracts all contents of a `.g3fc` archive to a destination directory.
* **`list` (alias: `l`)**: Lists the contents (files and directories) of a `.g3fc` archive.
* **`info` (alias: `i`)**: Exports the container's full metadata index to a JSON file for analysis.
* **`find` (alias: `f`)**: Searches for files inside a container by name pattern or regular expression.
* **`extract-single` (alias: `xs`)**: Extracts a single item (a specific file or directory) from an archive by its exact path.

***

## Command Details and Examples

### `create`
Creates a new G3FC archive from one or more source files or directories.

**Usage**: `create -o <path> [options] [input_paths...]`

**Arguments & Options**:
* `input_paths...` (Required): One or more source files or folders to add to the archive.
* `-o, --output <path>` (Required): The path for the output `.g3fc` file.
* `-p, --password <password>`: Encrypts the archive with the specified password.
* `-cl, --compression-level <1-22>`: Sets the Zstandard compression level. Defaults to `6`. Higher values mean better compression but are slower.
* `-gc, --global-compression`: Applies compression to the entire data block at once instead of per-file. Can improve compression ratios for archives with many small, similar files.
* `-fl, --fec-level <0-50>`: Sets the Forward Error Correction level as a percentage of parity data. `0` is disabled. A value of `10` adds 10% parity data to protect against corruption.
* `--split <size>`: Splits the archive data block into multiple files of a maximum size. Examples: `100MB`, `2GB`.

**Examples**:
* **Rust**: `g3fc-rust create -o my_stuff.g3fc "C:\My Documents" "D:\Backup\project.zip"`
* **Python**: `python g3fc.py create -o my_stuff.g3fc -p "secure!pass" --split 1GB ./project_files`
* **Go**: `g3fc-go create -o my_stuff.g3fc -cl 12 -gc ./config_files`

### `extract`
Extracts all files and directories from an archive.

**Usage**: `extract <archive_path> -o <dir_path> [options]`

**Arguments & Options**:
* `archive_path` (Required): The `.g3fc` file to extract.
* `-o, --output <dir_path>` (Required): The destination directory for the extracted files.
* `-p, --password <password>`: The password for an encrypted archive.

**Examples**:
* **C#**: `G3FC.exe extract my_stuff.g3fc -o "C:\Extracted Files"`
* **Rust**: `g3fc-rust extract my_stuff.g3fc -o ./output_dir -p "secure!pass"`

### `list`
Lists the contents of an archive without extracting them.

**Usage**: `list <archive_path> [options]`

**Arguments & Options**:
* `archive_path` (Required): The `.g3fc` file to inspect.
* `-p, --password <password>`: The password if the archive is encrypted.
* `--details`: Shows detailed information, including permissions, modification time, and checksum.
* `--unit <B|KB|MB|GB|TB>`: The unit to use for displaying file sizes. Defaults to `KB`.

**Examples**:
* **Python**: `python g3fc.py list my_stuff.g3fc`
* **Go**: `g3fc-go list my_stuff.g3fc -p "secure!pass" --details --unit MB`

### `info`
Exports the archive's complete, low-level file index to a JSON file. This is useful for scripting and programmatic analysis.

**Usage**: `info <archive_path> -o <json_path> [options]`

**Arguments & Options**:
* `archive_path` (Required): The `.g3fc` file to get info from.
* `-o, --output <json_path>` (Required): The path where the output JSON file will be saved.
* `-p, --password <password>`: The password if the archive is encrypted.

**Example**:
* **Rust**: `g3fc-rust info my_stuff.g3fc -o metadata.json -p "secure!pass"`

### `find`
Searches for files within an archive by matching a pattern against their paths.

**Usage**: `find <archive_path> <pattern> [options]`

**Arguments & Options**:
* `archive_path` (Required): The `.g3fc` archive to search in.
* `pattern` (Required): The text pattern to search for. By default, it's a case-insensitive "contains" search.
* `-p, --password <password>`: The password if the archive is encrypted.
* `--regex`: Treats the `pattern` as a regular expression for more advanced searching.
* `--unit <B|KB|MB|GB|TB>`: The unit for displaying file sizes. Defaults to `KB`.

**Examples**:
* **Simple find**: `g3fc.py find my_stuff.g3fc ".pdf"`
* **Regex find**: `g3fc-go find my_stuff.g3fc -p "pass" --regex "^documents/.*\.docx$"`

### `extract-single`
Extracts a single file or directory from the archive by its exact path.

**Usage**: `extract-single <archive_path> <file_in_archive> -o <dir_path> [options]`

**Arguments & Options**:
* `archive_path` (Required): The `.g3fc` archive to extract from.
* `file_in_archive` (Required): The exact, case-sensitive path of the file to extract as it appears in the `list` command.
* `-o, --output <dir_path>` (Required): The destination directory for the extracted item.
* -`p, --password <password>`: The password for an encrypted archive.

**Example**:
* **C#**: `G3FC.exe extract-single my_stuff.g3fc "documents/reports/2025_Q4_report.docx" -o C:\Temp`

***