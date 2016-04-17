# What is Blob Storage?
LazyLectureBot requires a large amount of blob storage. Blob storage generally refers to a large chunks of binary data that need to be stored together, such as video, audio, and other media forms. It is generally inefficient to store large blobs in the relational database (RDBMS). [See this stackoverflow question and answer](http://programmers.stackexchange.com/questions/150669/is-it-a-bad-practice-to-store-large-files-10-mb-in-a-database) for information on why this is often considered bad. 

In order to handle this requirement, we implement a blob storage system that uses the RDBMS to record and track blob metadata, and the we use the native file system of whatever machine is running LazyLectureBot to store actual blob data. As in most cases, we aim for cross-platform development support, and try to ensure that the blob storage system is compatible with standard operating systems including Windows and Linux. 

# Blob Storage Architecture

## Blob Storage Root (BSR)
In line with our goal to support multiple development environments, we define a configuration constant `BLOB_STORAGE_ROOT` that defines the root directory to store all blob files within. This constant is defined as `BLOB_STORAGE_ROOT` in the `lazy_lecture_bot/lazy_lecture_bot/settings.py` file. It can be set to any location on the file system. By default, it is set to the `tmp` directory within the main project directory. This should be sufficient for development purposes. 

## Blob Storage Organization
The organization of the files in the blob storage is specific in order to preserve performance. Every file stored in blob storage follows a storage pattern, and specific functions `store_bsr` and `read_bsr` are provided to make storing and reading files to and from blob storage easier. Blob storage is organized by date. Every file stored follows the pattern `BSR/year/month/day/hashed_filename` where year, month, and day are UTC times. Each file stored is hashed to produce a unique file name of valid characters. 

## Blob Storage Database Tables
A single table, `blob_storage`, keeps a record of files stored with a key-value lookup style table. `blob_storage` has only three columns: `blob_id`, `date_stored`, and `file_hash`. By using the `BLOB_STORAGE_ROOT` variable, `date_stored`, and `file_hash` keys we can now easily construct the absolute path to any file stored. It should be noted that the actual file name is not stored in `blob_storage`. The primary reasons for this is because storing a file hash allows us to determine if we're actually storing the same file, something to be avoided, and because `blob_storage` is a table designed to store raw file location data. In order to store additional information about files, other tables containing metadata, such as `video_segments`, should be used *in conjunction* with `blob_storage`. For instance, `video_segments` would reference `blob_storage` in order to define the location of the file stored on disk, while `video_segments` might also store information defining what the stored file actually is. 

