The C\# implementation of the G3FC archiver is designed for seamless integration into the .NET ecosystem. It's built as a set of static classes, making it straightforward to call its functions from any .NET application, such as a console app, a web service, or a Windows desktop application (WPF/WinForms), without needing to instantiate objects.

This guide focuses on how to use the core logic as a library. For setup and dependency information, please see the [[Getting Started (Installation & Dependencies)]] page.

-----

## Core Components

The project's logic is primarily organized into several static classes:

  * **`G3FCWriter`**: Contains all the high-level logic for creating `.g3fc` archives.
  * **`G3FCReader`**: Provides methods for reading an archive's metadata and extracting its contents.
  * **`G3FCCommands`**: Implements the logic for the specific command-line operations like `list` and `find`. These methods serve as excellent examples of how to combine the Reader and Writer functionalities.
  * **`G3FCHelpers`**: A utility class with low-level functions for core operations such as encryption (`EncryptAESGCM`), data serialization (`SerializeIndex`), and struct-to-byte conversions.
  * **Data Structures**: `MainHeader`, `Footer`, and `FileEntry` are the core C\# representations of the binary structures and metadata entries within the archive.

-----

## API Usage & Examples

Here's how to use the key methods to programmatically create and read G3FC archives.

### Creating an Archive

To create an archive, you configure a `Config` object, prepare a list of files, and call the main writer method.

  * **Method**: `G3FCWriter.CreateG3FCArchive(string outputFilePath, List<Tuple<string, string>> sourceFiles, Config config)`
  * **Description**: Takes a list of source files and bundles them into a `.g3fc` archive according to the specified configuration.
  * **Parameters**:
      * `outputFilePath`: The full path for the new `.g3fc` archive file.
      * `sourceFiles`: A list of tuples, where `Item1` is the full path to a source file on disk, and `Item2` is the relative path it should have inside the archive.
      * `config`: A `Config` object specifying options like password, compression level, and split size.

**Example**:

```csharp
using G3FC;
using System;
using System.Collections.Generic;

public class ArchiveCreator
{
    public static void CreateMyArchive()
    {
        // 1. Configure the archive creation options.
        var archiveConfig = new Config
        {
            CompressionLevel = 8,
            EncryptionMode = 1, // Enable encryption
            ReadPassword = "a_very_secure_password_123!",
            SplitSize = 1024 * 1024 * 500 // Split into 500MB chunks
        };

        // 2. Define the files to be added to the archive.
        var filesToAdd = new List<Tuple<string, string>>
        {
            Tuple.Create(@"C:\data\reports\annual_report.docx", "documents/annual_report.docx"),
            Tuple.Create(@"C:\data\images\logo.png", "assets/images/logo.png")
        };

        // 3. Call the writer to create the archive.
        try
        {
            G3FCWriter.CreateG3FCArchive(@"C:\archives\my_project.g3fc", filesToAdd, archiveConfig);
            Console.WriteLine("Archive created successfully!");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An error occurred: {ex.Message}");
        }
    }
}
```

### Reading an Archive's File Index

Before you can extract a file, you first need to read the archive's index to see what it contains.

  * **Method**: `G3FCReader.ReadFileIndex(string filePath, string readPassword)`
  * **Description**: Reads the archive's header and footer, finds and processes the file index, and returns a list of all file entries.
  * **Parameters**:
      * `filePath`: The path to the `.g3fc` archive.
      * `readPassword`: The password for the archive. Provide an empty string (`""`) if it's not encrypted.
  * **Returns**: A `List<FileEntry>` containing the metadata for every chunk in the archive.

**Example**:

```csharp
using G3FC;
using System;
using System.Collections.Generic;
using System.Linq;

public class ArchiveReader
{
    public static void ListArchiveContents(string archivePath, string password)
    {
        try
        {
            List<FileEntry> fileIndex = G3FCReader.ReadFileIndex(archivePath, password);

            Console.WriteLine($"Found {fileIndex.Count} entries in the archive.");

            // To list unique logical files, group by path.
            var uniqueFiles = fileIndex.GroupBy(entry => entry.Path).Select(g => g.First());

            foreach (var entry in uniqueFiles)
            {
                Console.WriteLine($"- Path: {entry.Path}, Size: {entry.UncompressedSize} bytes");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An error occurred: {ex.Message}");
        }
    }
}
```

### Extracting Files

Extraction involves reading the index, grouping file chunks, and then calling the extraction logic for each logical file.

  * **Method**: `G3FCReader.ExtractFileFromChunks(string archivePath, List<FileEntry> chunks, string destDir, string readPassword)`
  * **Description**: Reassembles and extracts a single logical file from its constituent chunks. This method is typically called after you've read the index and grouped the entries.
  * **Parameters**:
      * `archivePath`: The path to the main `.g3fc` file.
      * `chunks`: A list of `FileEntry` objects that all belong to the *same logical file* (i.e., they share a `ChunkGroupId` or are a single-chunk file).
      * `destDir`: The root directory where the file will be extracted.
      * `readPassword`: The password for the archive.

**Example**:

```csharp
using G3FC;
using System;
using System.Collections.Generic;
using System.Linq;

public class ArchiveExtractor
{
    public static void ExtractAll(string archivePath, string destination, string password)
    {
        try
        {
            // 1. Read the entire file index.
            List<FileEntry> allEntries = G3FCReader.ReadFileIndex(archivePath, password);

            // 2. Group all chunks by their unique file ID to handle split files correctly.
            var fileGroups = allEntries
                .GroupBy(entry => new Guid((entry.ChunkGroupId != null && entry.ChunkGroupId.Length == 16) ? entry.ChunkGroupId : entry.UUID))
                .Select(group => group.OrderBy(entry => entry.ChunkIndex).ToList())
                .ToList();
            
            Console.WriteLine($"Found {fileGroups.Count} logical file(s) to extract.");

            // 3. Loop through each group of chunks and extract the corresponding file.
            foreach (var chunkGroup in fileGroups)
            {
                G3FCReader.ExtractFileFromChunks(archivePath, chunkGroup, destination, password);
            }
            Console.WriteLine("Extraction complete.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An error occurred: {ex.Message}");
        }
    }
}
```

