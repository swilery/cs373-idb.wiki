#Making API Requests

##API documentation provide on Apiary.io
<http://docs.cs373idb6.apiary.io/#>

##General Request Description

Requests will be via GET to entire pillars(article, source, location) for a comprehensive list of each type of data. Also requests via GET may be made for specific articles, sources and locations. The API responds to GET requests for lists of all articles, sources and locations, as well as single articles, sources and locations. Data is returned in JSON form. Further information can be obtained at the [Apiary Documentation.](http://docs.cs373idb6.apiary.io/)

##Requests
###All Data Request
GET http://www.bestbytes.me/api/all

###Article Requests
GET http://www.bestbytes.me/api/articles/all

GET http://www.bestbytes.me/api/articles/page={page_num}

GET http://www.bestbytes.me/api/articles/id={id_num}

###Source Requests
GET http://www.bestbytes.me/api/sources/all

GET http://www.bestbytes.me/api/sources/page={page_num}

GET http://www.bestbytes.me/api/sources/id={id_num}

###Location Requests
GET http://www.bestbytes.me/api/locations/all

GET http://www.bestbytes.me/api/locations/page={page_num}

GET http://www.bestbytes.me/api/locations/id={id_num}