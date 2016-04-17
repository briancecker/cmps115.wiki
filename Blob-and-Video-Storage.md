# What is Blob Storage?
LazyLectureBot requires a large amount of blob storage. Blob storage generally refers to a large chunks of binary data that need to be stored together, such as video, audio, and other media forms. It is generally inefficient to store large blobs in the relational database (RDBMS). [See this stackoverflow question and answer](http://programmers.stackexchange.com/questions/150669/is-it-a-bad-practice-to-store-large-files-10-mb-in-a-database) for information on why this is often considered bad. 

In order to handle this requirement, we implement a blob storage system that uses the RDBMS to record and track blob metadata, and the we use the native file system of whatever machine is running LazyLectureBot to store actual blob data. As in most cases, we aim for cross-platform development support, and try to ensure that the blob storage system is compatible with standard operating systems including Windows and Linux. 

# Blob Storage Architecture

## Blob Storage Root (BSR)
In line with our goal to support multiple development environments, we define a configuration constant `BLOB_STORAGE_ROOT` that defines the root directory to store all blob files within. This constant is defined as `BLOB_STORAGE_ROOT` in the `lazy_lecture_bot/lazy_lecture_bot/settings.py` file. It can be set to any location on the file system. By default, it is set to the `tmp` directory within the main project directory. This should be sufficient for development purposes. 

## Joining the BSR
With the BSR now in place, we now store paths in the database as *relative paths*, not absolute. 


