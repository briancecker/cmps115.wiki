
############### Header 10 Search Configuration

Setting up Search: Overview

Our Search configuration consists of two platforms that interact with our previously created SQLite database tables. The first of these is Django's Haystack and the second is ElasticSearch 2.4.1 by Elastic. ElasticSearch
acts as a backend server for efficiently finding desired information from a user's queries. Haystack acts a middle
man in order to properly integrate ElasticSearch with our Django web application, since ElasticSearch is not 
native to Django.


