# **Database Configuration**

We used an SQLite database to host all our stored data. This was for several reasons, the first was that it comes portable with any Django web application and secondly, it scales rather easily when large storages of data like that contained in video and audio file are stored separately in a file system. Finally within a django web app database tables can be easily created using django's ORM and stored a file called `models.py`.

# models.py

Our database schema are organized in a way so that they represent a hierarchy. At the top of this hierarchy we have our `videos` table. Each video contains its own transcript which is stored in our `transcripts` table. Additionally, each video is broken down into short video an audio segments which are stored in our `Segments` table. Each of our transcripts is broken down further into short text field and stored in a table called `Utterances`. Finally these "utterances" are broken down into single word and stored in our `token` table. This final table allows us to search for individual words and find them within the transcripts.
