
# **Search Configuration**

**Setting up Search: Overview**

Our Search configuration consists of two platforms that interact with our previously created SQLite database tables. The first of these is Django's Haystack and the second is ElasticSearch 2.4.1 by Elastic. ElasticSearch
acts as a backend server for efficiently finding desired information from a user's queries. Haystack acts a middle
man in order to properly integrate ElasticSearch with our Django web application, since ElasticSearch is not 
native to Django.

**Setting up Search: Creating Indices**

The first step in this process is to create a file name `search_indexes.py` which must be placed in Django's `main` module. This file consists of a list of classes, each of which represent a different searching index/model. For example, our `class videoIndex` holds all information necessary for searching for videos based on similarity of title/subject. All classes created in this file must inherit both `indexes.SearchIndex` and `indexes.Indexable`. Additionally they must define a `get_model` function which retrieves the table from `models.py` for which is corresponds. In our example, this corresponds to our `Videos` class in `models.py`.
Finally we list all attributes from the class which we want to retrieve along with our search and define a `text` attribute. This attribute is what ElasticSearch will actually be searching for/through.

Next we create a text file located in `templates/search/indexes/main`. Continuing with our example, we would call this file `video_text.txt` and it will contain the attributes we a searching through (usually our `text` field from `search_indexes.py`) For example, our's contain `{{ objects.text }}`.

**Setting up Search: Putting it all together**

Finally we must make additions to `settings.py` inorder to define where the ElasticSearch server will run and where Haystack can find it. We create a Dictionary containing `'ENGINE':'haystack.backends.elasticsearch_backend.ElasticsearchSearchEngine',` to specify which server we are using, `'URL': os.environ.get('HAYSTACK_URL', 'http://127.0.0.1:8001/'),` to specifiy where haystack can find the server and finally,`'INDEX_NAME': 'haystack'`, and `"SETTINGS_NAME": "default"`, since we are using default configurations. 

**Note:**
Once all this is completed we must run `python manage.py rebuild_index` in order to keep the index up to date when information is added to the database. Alternatively we can add to `settings.py` the line,
`HAYSTACK_SIGNAL_PROCESSOR = 'haystack.signals.RealtimeSignalProcessor'` to have it done by haystack.


