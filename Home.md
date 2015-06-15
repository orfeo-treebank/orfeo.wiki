Welcome to the Orfeo wiki!

The project [ANR ORFEO](http://www.projet-orfeo.fr/) has multiple components. It involves the collection of linguistic data on both spoken and written modern French from a number of sources; harmonisation, alignment and additional annotation of the collected data; long-term storage of the data; and search and exploration. The repositories in this GitHub organisation cover the last point: a search and discovery tool for spoken and written corpora.

## The user inteface

The interface is a loose confederation of three distinct tools.

*Structural search* is provided using [ANNIS](http://annis-tools.org/) (with minor modifications specific to project Orfeo):

![Annis interface](/images/annis.png)

*Sample pages* provide a view to each sample, with a summary of the metadata as well as a text-aligned audio player (for spoken corpora) and syntactic trees for all the locutions in the text:

![Sample page](/images/samplepage.png)

The *text search* provides a search interface into the corpora, powered by [Apache Solr](http://lucene.apache.org/solr/) (using the [Blacklight](http://projectblacklight.org/) library), with a faceted browser for filtering by metadata values.

The integration between the three tools is rather limited, essentially in the form of links from search results to sample pages and vice versa. The two search applications have their own advantages and drawbacks, e.g. using the syntax tree as part of the query is possible in structural search, while text search allows for easy combination of metadata constraints on a query.
