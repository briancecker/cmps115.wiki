# What is Blob Storage?
LazyLectureBot requires a large amount of blob storage. Blob storage generally refers to storing large chunks of binary data that need to be stored together, such as video, audio, and other media forms. It is generally inefficient to store large blobs in the relational database (RDBMS). [See this stackoverflow question and answer](http://programmers.stackexchange.com/questions/150669/is-it-a-bad-practice-to-store-large-files-10-mb-in-a-database) for information on why this may be considered bad practice. In order to handle this requirement, we implement a blob storage system that uses the RDBMS to record and track blob metadata, and the we use Amazon S3 to store actual blob data. 

# Blob Storage Architecture

## Blob Storage Database Tables
A single table, `BlobStorage`, keeps a record of files stored with a key-value lookup style table. `BlobStorage` has only three columns: `id`, `date` (as a UTC datetime object), and `file_name`. The BlobStorage class also provides two methods, `get_blob` and `get_url` that get the blob as bytes from S3 and get the url to the blob in S3, respectivly. In order to store additional information about files, other tables containing metadata, such as `Videos` or `Segments`, should be used *in conjunction* with `BlobStorage`. For instance, `Videos` references `BlobStorage` in order to define the location of it's audio and video files stored on disk, while the `Videos` table itself defines other video metadata. 

# Using Blob Storage
## Storing Files in Blob Storage
To store a file in blob storage, use the `store_bsr_data` function provided in `modules/blob_storage.py`. This function creates a file name for the data to be stored, stores it in S3, creates a `BlobStorage` entry, and returns the corresponding `BlobStorage` object. 

## Retrieving Files from Blob Storage
In order to retrieve the blob as bytes or to retrieve the url call the blob's `get_blob` and `get_url` methods, respectively. 
