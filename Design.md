# Design

## Layout

The navigation well and search function will be visible on all pages for ease of use. It is conveniently located at the top of the page and resizes automatically depending on resolution and/or window size. The layout of each page is structured with Bootstrap in a column and grid form. AngularJS fields appear in the templated pages and display embedded information via Flask.

### Splash

The splash page with be the main entry point for users, this page will display different news articles depending on the current web scrape from different APIs used. From this page the navigation well is available for visitors to explore the interactive tables constructed from our database of news articles, sources and locations. The navigation well is a Bootstrap navbar with links to our other main pages.

### About

The about page lists details of the team, data, and tools used during development. Data from GitHub includes: number of commits, number of issues, and unit tests written. Both site totals and individual totals are displayed. Lists of each of the tools, links to the APIs the data was obtained from, and links to relevant sites are also provided.

### Main Pillar Pages

Each of our database pillars is represented by a separate page displaying a table of the current applicable data such as source, location or article lists. The page itself uses a layout with Bootstrap to display the navigation well and the table. Each table is sort-able and gives links to specific individual data pages where appropriate.

### Single Pages

To complement the main pillar pages, single pages are able to be navigated to from each main pages table links. This redirection will take the visitor to a page about a single source, location or article. Specific information on each is displayed such as full article text and large images not easily displayed on the condensed tabular format of the main pillar pages.
