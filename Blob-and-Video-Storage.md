# What is Blob Storage?
LazyLectureBot requires a large amount of blob storage. Blob storage generally refers to storing large chunks of binary data that need to be stored together, such as video, audio, and other media forms. It is generally inefficient to store large blobs in the relational database (RDBMS). [See this stackoverflow question and answer](http://programmers.stackexchange.com/questions/150669/is-it-a-bad-practice-to-store-large-files-10-mb-in-a-database) for information on why this may be considered bad practice. 

In order to handle this requirement, we implement a blob storage system that uses the RDBMS to record and track blob metadata, and the we use the native file system of whatever machine is running LazyLectureBot (or some other cloud storage) to store actual blob data. As in most cases, we aim for cross-platform development support, and try to ensure that the blob storage system is compatible with standard operating systems including Windows, Linux, and potentially cloud storage options as well. 

# Blob Storage Architecture

## Blob Storage Root (BSR)
In line with our goal to support multiple development environments, we define a configuration constant `BLOB_STORAGE_ROOT` that defines the root directory to store all blob files within. This constant is defined as `BLOB_STORAGE_ROOT` in the `lazy_lecture_bot/lazy_lecture_bot/settings.py` file. It can be set to any location on the file system. By default, it is set to the `tmp` directory within the main project directory. This should be sufficient for development purposes. 

## Blob Storage Organization
The organization of the files in the blob storage is specific in order to preserve performance. Every file stored in blob storage follows a storage pattern, and specific functions `store_bsr` and `read_bsr` are provided to make storing and reading files to and from blob storage easier. Blob storage is organized by date. Every file stored follows the pattern `BSR/year/month/day/file_hash` where year, month, and day are determined by current UTC time at the storage call. Each file stored is hashed to produce a unique file name with valid characters. 

## Blob Storage Database Tables
A single table, `blob_storage`, keeps a record of files stored with a key-value lookup style table. `blob_storage` has only three columns: `blob_id`, `date_stored` (as a UTC datetime object), and `file_hash`. By using the `BLOB_STORAGE_ROOT` variable, `date_stored`, and `file_hash` keys we can now easily construct the absolute path to any file stored. It should be noted that the `file_hash` column is the name of the file on disk, not the hash of the name of the file. `file_hash` is the hash of the entire file stored, and the primary reason for using this system is because storing a file hash allows us to determine if we're actually storing the same file, something to be avoided, and because `blob_storage` is a table designed to store raw file location data only, not metadata. In order to store additional information about files, other tables containing metadata, such as `video_segments`, should be used *in conjunction* with `blob_storage`. For instance, `video_segments` would reference `blob_storage` in order to define the location of the file stored on disk, while `video_segments` might store data defining the time range of the video and other metadata. 

# Using Blob Storage
## Storing Files in Blob Storage
To store a file in blob storage, use the `store_bsr` function provided in `modules/blob_storage.py`. **Important:** It is not the responsibility of the blog storage system to check if the data beind stored is a duplicate of already stored data. This requires database interaction and creates a circular dependency between the database and blob storage. In many cases, it might be smart to first check the database for already existing `file_hash` entries. In order to hash a file without storing it, use the `file_to_hashed_name` function in `blob_storage.py`. 

## Retrieving Files from Blob Storage
To retrieve a file from blob storage, use the `read_bsr` function provided in `modules/blob_storage.py`. This function requires some form of identifying information, and then constructs the absolute path to the file on the file system as a result. A function, `find_by_hash` is also provided mostly for internal use with `store_bsr`, but it may be useful for other purposes as well. 

