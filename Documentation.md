After reading the Getting Started section, you will need to know more about the three repositories that make up the Ahmia Search Engine.

## Ahmia-Site
This repository contains the code for the main Ahmia website. It consists of three main folders: requirements, conf and ahmia. The requirements folder contains the requirements files for both the production code used on the website and the development requirements used during development. The conf folder contains the configuration files for the server. The ahmia folder contains the django code for the website. When contributing to this repository, you will most likely be changing the ahmia folder.

#### Ahmia folder
The ahmia folder consists of 3 apps: ahmia, search, apps. The ahmia app contains the front-end of the website, most of the back-end of the website and the needed utility functions for other apps. The search app consists of the code that handles the search functionality of the website. The stats app consists of the statistics that are gathered by the Ahmia website.

## Ahmia-Crawler
This repository contains all the crawlers used by Ahmia. The crawlers are built using the Scrapy framework. The Ahmia search engine uses 2 crawlers, one for the Tor network and the other for the I2P network.

## Ahmia-Index
This repository contains the code used by the index. ElasticSearch is used for indexing content on Ahmia.
