The following is a high level description of the attributes of the objects currently present in the database, and relationships among all these objects.

## Articles

### Attributes:
* **id_num**: The unique number identifier for the corresponding article.
* **title**: The title of the article.
* **description**: An overview of the article's contents. 
* **pubDate**: The date the article was published.
* **image_link**: URL link to the article's embedded image.
* **category**: Article's topic's category.
* **external_article_link**: URL link to the text article.
* **external_source_link**: URL link to the publisher's article web page.
* **source_name**: Name of the publisher
* **region**: The continent where the publisher is located at.

### Relationships:
* **Source**: The publisher of this article.
* **Location**: The location of the publisher of this article.

## Sources

### Attributes:
* **id_num**: The unique number identifier for the corresponding source.
* **id_name**: name of the source. Used for the purpose of pulling data from the database.
* **language**: Language the article was published in. 
* **description**: Publisher's pickup line in order to brainwash the masses.
* **smallLogoURL**: URL link to the publisher's small version of the logo.
* **mediumLogoURL**: URL link to the publisher's medium version of the logo.
* **largeLogoURL**: URL link to the publisher's large version of the logo.
* **category**: Range of article categories the publisher posts on its website.
* **external_link**: Link to the source's homepage.
* **name**: The name of the publisher.
* **region**: The continent where the publisher is located at.
* **country**: The country where the publisher is located at.

### Relationships:
* **Location**: The location of this publisher.
* **Article**: Articles published by this source.

## Locations

### Attributes:
* **id_num**: The unique number identifier for the corresponding location.
* **currencies**: name of the accepted currency in this country.
* **latlng**: latitude and longitude pointing to the generic location of this country. 
* **capital**: The capital city of the country.
* **population**: population size.
* **topLevelDomain**: Internet top level domain reserved for this country.
* **languages**: Languages spoken in this country.
* **name**: Name of the country.
* **region**: Continent this country is located at.

### Relationships:
* **Source**: Publishers present in this location.
* **Article**: Articles which source is present in this location.
