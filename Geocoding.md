# Geocoding

(work in progress)

RecordManager can enrich records with coordinates (points and polygons) during Solr indexing. For the enrichment to work, Mongo collection "location" must be populated. RecordManager will search for "place", taken from geographic_facet Solr field, in the collection and take its "location" field, which must be in [WKT](http://en.wikipedia.org/wiki/Well-known_text) format.

Geocoding is enabled with the settings in Geocoding section recordmanager.ini. solr_field must correspond to an index field of type solr.SpatialRecursivePrefixTreeFieldType. See [Solr Wiki](http://wiki.apache.org/solr/SolrAdaptersForLuceneSpatial4) for more information.

## Populate the Collection

RecordManager comes with a tool to populate the location collection using OpenStreetMap Nominatim service. See http://wiki.openstreetmap.org/wiki/Nominatim_usage_policy first if you use OpenStreetMap's Nominatim service.

First you need to make a list of the locations, or the most important ones. This can be accomplished in many ways, but one is to use the field count function available in RecordManager:

`php manage.php --func=count --field=geographic_facet` > geonames.txt

The resulting file contains all the values of geographic_facet and their count in descending order. This allows you to cut the file at some point to exclude e.g. values that have been used only once (typically mistakes). Then get rid of the counts and non-unique lines:

`perl -pi -e 's/:.*//' geonames.txt`

`sort -fu geonames.txt > geonames_sorted.txt`

Now you have a file that can be used as input for the population process:

`php manage.php --func=updategeocoding --file=geonames_sorted.txt`

### Polygon simplification

To enable polygon simplification, the GEOS library needs to be installed. See https://github.com/phayes/geoPHP/wiki/GEOS for installation instructions. Make sure that you install the PHP extension (configure with --enable-php). 
   
If you change the simplification parameters, you need to resimplify the stored locations:

`php manage.php --func=resimplifygeocoding`

Since the original polygons are also stored in location collection, this is faster than using the updategeocoding function.

## Create Lookup Index

For quick lookup, an index must created for the location collection especially if the collection is large. Execute this command in mongo shell:

    db.location.ensureIndex({place: 1});
    
    