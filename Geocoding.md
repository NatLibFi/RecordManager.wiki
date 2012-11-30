# Geocoding

(work in progress)

RecordManager can enrich records with coordinates during Solr indexing. For the enrichment to work, Mongo collection "location" must be populated. RecordManager will search for "place" in the collection and take its "lat" and "long" fields.

Geocoding is enabled with setting geocoding=field_name in recordmanager.ini. Field name must correspond to an index field of type solr.SpatialRecursivePrefixTreeFieldType. See [Solr Wiki](http://wiki.apache.org/solr/SolrAdaptersForLuceneSpatial4) for more information.

## Populate the Collection

RecordManager doesn't come with tools to populate the location collection, but here are quick instructions on how to import NGIA GNS country files for international data and USGS BGS names files for U.S. data.

### NGIA

1. Download the relevant country files or the entire country files dataset from [http://earth-info.nga.mil/](http://earth-info.nga.mil/gns/html/namefiles.htm)
2. Extract the file and process its contents into a csv file ready for mongoimport:

        echo "place,importance,lat,long" > coord.txt
        tail -n+2 geonames_dd_dms_date_yyymmdd.txt | awk -F "\t" '{ print $23","$12","$4","$5 }' >> coord.txt

3. Import the file to Mongo:

        mongoimport --db recman --collection location --type csv --headerline --file coord.txt
        
### USGS

1. Download the names file from [http://geonames.usgs.gov/](http://geonames.usgs.gov/domestic/download_data.htm)
2. Extract the file and process its contents into a csv file ready for mongoimport:

        echo "place,importance,lat,long" > coord.txt
        tail -n+2 NationalFile_yyyymmdd.txt | awk -F "|" '{ if ($3 == "Populated Place") print $2",0,"$10","$11; else print $2",,"$10","$11 }' >> coord.txt

3. Import the file to Mongo:

        mongoimport --db recman --collection location --type csv --headerline --file coord.txt
       
## Create Lookup Index

For quick lookup, an index must created for the location collection. Execute this command in mongo shell:

    db.location.ensureIndex({place: 1});
    
    