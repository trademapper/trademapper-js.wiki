## Getting Started

There's a hosted version at http://trademapper.aptivate.org/.
You can see some [test data preloaded](http://trademapper.aptivate.org/?csvtype=cites&loadcsv=http://trademapper.aptivate.org/sample_data/cites/cites_unicorn.csv).

Beyond that, please view our [TradeMapper user guide](https://docs.google.com/document/d/18Jrz2NuXHWs20fOz7E8hxtmY58SApn4wDqVHQheChwA/pub?embedded=true).

## Data

Currently TradeMapper accepts data in CSV format from the CITES and ETIS
databases.  The CSV data never leaves your computer when you upload it.

We include one file in CITES format - [cites_unicorn.csv](https://raw.githubusercontent.com/trademapper/trademapper-js/master/trademapper/sample_data/cites/cites_unicorn.csv) - that you can play with locally or [online](http://trademapper.aptivate.org/?csvtype=cites&loadcsv=http://trademapper.aptivate.org/sample_data/cites/cites_unicorn.csv).  You can download further CITES data from http://trade.cites.org/ and use that with TradeMapper.

We plan to suport other data formats soon.

## URL Parameters

You can do some configuration of TradeMapper by adding URL parameters.  The ones currently used are:

* arrowType - can be `plain-arrows` or `spiral-tree` - this affects how the arrows are drawn (default: `plain-arrows`)
* maxarrowwidth - the maximum width of the arrows, in pixels (default: 25)
* minarrowwidth - the minimum width of the arrows, in pixels (default: 1)
* loadcsv: the URL of a CSV file to be loaded.  The csvtype parameter must also be present or this will be ignored. No default.
* csvtype: the "type" of CSV file to be loaded.  The supported values are currently "cites", "etis" and "seizure".   The loadcsv parameter must also be present or this will be ignored.

So for example you could have:

* http://trademapper.aptivate.org/?arrowType=spiral-tree&maxarrowwidth=40&minarrowwidth=2 - use the flowmap arrows and make them wider.
* http://trademapper.aptivate.org/?csvtype=cites&loadcsv=http://trademapper.aptivate.org/sample_data/cites/cites_unicorn.csv - when the map loads, load the CSV at http://trademapper.aptivate.org/sample_data/cites/cites_unicorn.csv as a cites CSV and display the result.