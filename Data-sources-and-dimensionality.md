##Data sources

To achieve our goals, we need:

* statistics on pageviews
* a list of health and care related pages to work as a filter.

Page view statistics, in the form of hourly dumps, are found here: https://dumps.wikimedia.org/other/pagecounts-all-sites/

Authoritative documentation of the dumps: https://wikitech.wikimedia.org/wiki/Analytics/Data/Pagecounts-all-sites

A list of all pages in the medicine project is here: https://en.wikipedia.org/wiki/Wikipedia:WikiProject_Medicine/Lists_of_pages/Articles

##Dimensionality

Real-time visualization is a bit of a misnomer here. Data on pageviews become instantaneously available once per hour. Records contain page title, number of views and traffic generated, but not a timestamp, so we need to distribute events that become available in one shot over the space of one hour. 

* Each Wikipedia hourly dump is about 100 Mb and contains around 7 million records
* WikiProject Medicine contains 30,765 articles. **These are English language articles only**. To use this English-language articles list as an entry point to the complete list of all medicine-related articles in all Wikipedias of any language, we need to go through [WikiData](https://github.com/spaghetti-open-data/visualizing-self-diagnosis/wiki/Using-Wikidata-to-build-a-list-of-care-related-Wikipedia-articles).

We ran a test over **one hour** at random (2015-11-01 06:00:00). The result was this:

* 29,424 articles were viewed at least once during that hour.
* the maximum number of views per page was 495.
* the mean number of views per page is ~ 6.
* the total number of pageviews of articles in the WikiProject Medicine was ~ 184,000 during that one hour.
