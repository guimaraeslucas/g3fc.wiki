To maximize compatibility, G3FC is also available as a C-compatible dynamic library (`libg3fc`). This library exposes the core functionality of the high-performance Rust implementation through a stable C Application Binary Interface (ABI).

This makes it possible to use G3FC from almost any programming language that supports a Foreign Function Interface (FFI), such as PHP (via FFI), Python (via ctypes), C\#, Node.js, and many others. While it was primarily designed with PHP FFI in mind, it can be used by any language capable of calling C functions.

-----

## API Reference

The C API is divided into three categories: Action Functions, Query Functions, and Utility Functions.

### Action Functions

These functions perform an operation like creating or extracting an archive.

  * **Return Value**: They return an `int32_t` status code. `0` indicates success, and `-1` indicates an error.
  * **Error Handling**: If a function returns `-1`, you should call `g3fc_last_error_message()` to get a description of what went wrong.

<!-- end list -->

```c
// Creates a new G3FC archive. All arguments are passed as a single JSON string
// to allow for flexible configuration.
int32_t g3fc_create_archive(const char* json_args);

// Extracts the full contents of an archive to a specified directory.
int32_t g3fc_extract_archive(const char* archive_path, const char* output_dir, const char* password);

// Extracts a single file or directory from an archive.
int32_t g3fc_extract_single(const char* archive_path, const char* file_in_archive, const char* output_dir, const char* password);
```

**`g3fc_create_archive` JSON Arguments Example:**

```json
{
  "output_path": "/path/to/my_archive.g3fc",
  "input_paths": ["/path/to/source_dir", "/path/to/file.txt"],
  "password": "my_secure_password",
  "compression_level": 10,
  "global_compression": false,
  "fec_level": 5,
  "split_size": "500MB"
}
```

### Query Functions

These functions request information from an archive and return it as a JSON string.

  * **Return Value**: They return a `char*` (a pointer to a string). On success, this string contains a JSON response. On failure, it returns `NULL`.
  * **Memory Management**: The returned string is allocated on the heap inside the Rust library. **You are responsible for freeing this memory** by passing the pointer to `g3fc_free_string()` after you are done with it to prevent memory leaks.

<!-- end list -->

```c
// Lists all logical files in an archive and returns a JSON array of file objects.
char* g3fc_list_files(const char* archive_path, const char* password);

// Returns a detailed JSON array of all file chunks and their metadata.
char* g3fc_info_export_json(const char* archive_path, const char* password);

// Finds files matching a pattern and returns a JSON array of results.
char* g3fc_find_files(const char* archive_path, const char* pattern, const char* password, bool is_regex);
```

### Utility Functions

These functions are used for error handling and memory management.

```c
// Returns a pointer to a string containing the last error message that occurred.
// This string must also be freed with g3fc_free_string().
char* g3fc_last_error_message();

// Frees the memory allocated by Rust for a string returned by any of the
// query functions or the error function.
void g3fc_free_string(char* s);
```

-----

## Usage Example (PHP FFI)

Here is a practical example of how to load and use `libg3fc` from a PHP script.

```php
<?php

// 1. Define the C library and its function signatures.
// Adjust the path to your .so, .dll, or .dylib file.
$ffi = FFI::cdef(
    "
    // Query Functions
    char* g3fc_list_files(const char* archive_path, const char* password);
    
    // Utility Functions
    char* g3fc_last_error_message();
    void g3fc_free_string(char* s);
    ",
    "./libg3fc.so" 
);

$archivePath = "/path/to/my_archive.g3fc";
$password = "my_secure_password";

// 2. Call a query function from the library.
$jsonResultPtr = $ffi->g3fc_list_files($archivePath, $password);

if ($jsonResultPtr === null) {
    // 3. Handle errors if the call fails.
    $errorPtr = $ffi->g3fc_last_error_message();
    $errorMessage = FFI::string($errorPtr);
    
    // IMPORTANT: Free the error message string.
    $ffi->g3fc_free_string($errorPtr);
    
    die("G3FC Error: " . $errorMessage);
}

// 4. Convert the C string pointer to a PHP string.
$jsonResult = FFI::string($jsonResultPtr);

// 5. IMPORTANT: Free the memory allocated by the library as soon as you are done with the string.
$ffi->g3fc_free_string($jsonResultPtr);

// 6. Now you can use the JSON data in PHP.
$files = json_decode($jsonResult, true);

echo "Files in archive:\n";
foreach ($files as $file) {
    printf("- %s (%d bytes)\n", $file['path'], $file['uncompressed_size']);
}

?>
