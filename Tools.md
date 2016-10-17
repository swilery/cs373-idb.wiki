##Front-End Tools
Front-End Tools Description Here

##Back-End Tools
Back-End Tools Description Here

##Data Sources
An API called [News API](https://newsapi.org/) was used to obtain information about news articles from sixty-six different news sources. A single HTTP request was made to obtain information about the news sources including, most importantly, their string identifier. Using this string identifier, a python script was able to iterate over each of the sources and make an HTTP request for the article metadata stored by News API for that particular source.

A second API called [REST Countries](http://restcountries.eu/) was used to collect information about the countries where sources were located and where articles were from/about.

The information from the two APIs was used to create the initial static HTML pages.

APIary is an API documentation tool used to document and outline the RESTful API that our website will provide. Developers will be able to obtain json formatted data from our website regarding articles, sources, and locations.