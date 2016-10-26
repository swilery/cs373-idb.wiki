#Overview of an Article

##Articles appear in one of three different places:

### Splash page

The splash page displays a small number of current articles and select articles may appear here for quick and easy access to the full article. This provides direct access to the article and circumvents the table pages which may offer too much information for some users. We used Bootstrap templates with their awesome grids and columns so that the page will resize itself based on window size and resolution.

### Main Pillar page (table pages)

The article table page offers a comprehensive look at all the articles with excerpts of text in addition to logos, names of sources and locations. From this page specific articles may be navigated to and the table is sort-able by each of the attributes of the article. Each title is clickable and will load the template single article page. The template page receives specific information from Flask and the backing database to display and embed the article data without having static pages for each article.

### Individual pages

This pages are made from templates and content is embedded with Flask and AngularJS. These pages provide large images and full text of each article, as well as pertinent links for more information. The navigation well and search function are also available here to return to either the splash page or a main pillar page. Any images associated with the article will be displayed also. The individual page provides links to other individual pages for the appropriate source and location.
