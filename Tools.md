##Front-End Tools
The front-end of the website is implemented using CSS, [Bootstrap](http://getbootstrap.com/), Javascript, and [AngularJS](https://angularjs.org/). Bootstrap grid layout was used heavily in all pages to give a structured look and feel. AngularJS and Flask are used to embed data dynamically allowing minimal static HTML.

##Back-End Tools
The back-end of the website consists of two parts, the database and the web framework.

The database will be implemented using [SQLAlchemy](http://www.sqlalchemy.org/) and [PostgreSQL](http://www.postgresql.org/).

The web framework is implemented using Python and Flask to allow the website to be run as an application. Flask also serves to handle routing and to insert static content into the HTML page templates.

##Data Sources
An API called [News API](https://newsapi.org/) was used to obtain information about news articles from sixty-six different news sources. A single HTTP request was made to obtain information about the news sources including, most importantly, their string identifier. Using this string identifier, a python script was able to iterate over each of the sources and make an HTTP request for the article metadata stored by News API for that particular source.

A second API called [Newslookup](http://www.newslookup.com/api_docs.html) was used to obtain additional news articles. This API allowed HTTP requests to be made by geographic region enabling articles to be organized by location. This API provided a wider variety of locations information than what was found in the News API.

A final API called [REST Countries](http://restcountries.eu/) was used to collect information about the countries where sources were located and where articles were from/about.

The information from the News API and REST Countries API was used to create the initial static HTML pages. Data obtained from the Newslookup API will be incorporated into the final database at a later time.

[APIary](https://apiary.io/) is an API documentation tool used to document and outline the RESTful API that our website will provide. Developers will be able to obtain json formatted data from our website regarding articles, sources, and locations.