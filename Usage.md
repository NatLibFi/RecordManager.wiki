# RecordManager Usage

Here are some basic instructions for using RecordManager. 

See [Command-Line Reference](Command-Line-Usage) for full documentation on the command-line programs and their parameters.

## General Workflow

The general workflow is:

1. Get data into RecordManager's Mongo database

        php import.php --source=xyz --file=xyz
or
    
        php harvest.php --source=xyz

2. Deduplicate (Required only if deduplication is used -- N.B. For any data source where dedup=true, deduplication must be run before the records are eligible for loading into Solr. Otherwise they are ignored in Solr update until deduplication is completed.)

        php manage.php --func=deduplicate
    
3. Load records into Solr

        php manage.php --func=updatesolr

It is also possible to test updating Solr with a single record to see what's going in:

    php manage.php --func=updatesolr --single=source.recordid --verbose --nocommit
    
Use a value of the "_id" field in MongoDB for "source.recordid". Verbose flag makes RecordManager display much more information on the screen, and nocommit avoids the final commit so that the script ends quickly, but the record may not be immediately visible in Solr.

It is also possible to renormalize a record or a data source if there was a problem with the normalization rules:

    php manage.php --func=renormalize --source=xyz --verbose

or

    php manage.php --func=renormalize --single=source.recordid --verbose

See [Command-Line Reference](Command-Line-Usage#management) for all available options.

## Examples

First of all, the general settings are entered in conf/recordmanager.ini and all data sources are defined in conf/datasources.ini. 

The logging facility in RecordManager can send email alerts when fatal errors occur (configured in recordmanager.ini). This helps monitor the system when processes are run in unattended mode (e.g. from crontab).

See [Configuration](Configuration) for more information on the configuration files.

Please note that RecordManager's **record classes don't currently handle namespaces** properly, so take care to get rid of them during the import or harvesting process.

### MARC via OAI-PMH

Here is a sample configuration for an OAI-PMH repository providing records in MARC format:

    [samplesource]
    url = http://oai-phm-provider/base-path
    metadataPrefix = marc21
    ;verbose = true
    ;debuglog = oai.log
    institution = MyInst
    format = marc
    dedup = true
    componentParts = as_is

The harvesting can be started with the harvest command (if the source parameter is not provided, all data sources are harvested):

     php harvest.php --source=sampleinstitution

### DC via OAI-PMH

Here is another sample for harvesting dublin core records that require some normalization:

    [samplesource_subset]
    institution = MyInst
    url = http://oai-phm-provider/base-path
    metadataPrefix = oai_dc
    set = oai-pmh-set
    oaipmhTransformation = strip_namespaces.xsl 
    normalization = helmet.properties 
    format = dc
    dedup = true
    idPrefix = samplesource

In this case oaipmhTransformation points to an XSL transformation that is done for the OAI-PMH responses before any further processing. normalization points to a normalization transformation configuration file. Everything related to transformations resides in transformations directory. idPrefix can be used if there are multiple data source definitions for the actual data source (i.e. need to harvest a couple of different OAI-PMH sets from a single database).

### DC from a File

Here is yet another sample for importing from files dublin core records that require some normalization:

    [samplesource_subset]
    institution = MyInst
    url = http://oai-phm-provider/base-path
    metadataPrefix = oai_dc
    set = oai-pmh-set
    preTransformation = strip_namespaces.xsl 
    normalization = helmet.properties 
    format = dc
    dedup = true
    idPrefix = samplesource

In this case preTransformation points to an XSL transformation that is done for the file to be imported before any further processing. 

### Deduplication

When harvesting or importing is done, deduplication can be run:

    php manage.php --func=deduplicate

Deduplication will go through all data sources with dedup=true in their settings and create deduplication keys for the records. Deduplication keys can be used to e.g. group the records during search, or a custom export routine that combines the records could be created.

### Renormalization

If normalization rules are changed, normalization can be re-executed without harvesting records anew:

    php manage.php --func=renormalize --source=datasource

Note that if deduplication is enabled for the data source, deduplication must be run after renormalization before the records will be sent to the Solr index in updatesolr function. 

### Updating Solr

When all is done, let's update the Solr index with any new, changed or deleted records:

    php manage.php --func=updatesolr

By default, RecordManager tracks last Solr update date and only processes new changes. `--from` parameter can be used to force processing from a given date (e.g. `--from=2011-01-01`). `--all` parameter instructs RecordManager to disregard the dates completely and load all records.

## Deleting a Data Source

It is important to follow specific steps when deleting a data source, since the records may be indexed in Solr and may also be part of a group of deduplicated records. Because of this, the recommended steps to delete a data source are:

1. Mark the data source deleted:
    
        php manage.php --func=markdeleted --source=datasource

2. Run deduplication (if in use):

        php manage.php --func=deduplicate
        
3. Update Solr index:

        php manage.php --func=updatesolr
        
4. Delete the data source from RecordManager's database:

        php manage.php --func=deletesource --source=datasource --force
        
5. Remove the configuration from datasources.ini  
  

## Records in the Mongo Database

RecordManager stores the records in the Mongo database defined in recordmanager.ini (default recman) in record collection. Records from different sources are distinguished using the source prefix in their ID's (_id in Mongo) and source_id field.

You can start the Mongo shell from command line using the command:

    mongo recman

In the shell e.g. the following command can be used to display records:

    db.record.find()