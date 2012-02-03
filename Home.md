# Introduction

RecordManager provides metadata management functionality that can be useful e.g. for getting data into the search index of a discovery service. It uses MongoDB as the database for storing and processing the metadata. Multiple record formats can be used with pluggable record drivers. RecordManager provides the following main functions:

* Harvest records using OAI-PMH protocol
* Import records from files
* Split records using XSLT
* Normalize records using XSLT
* Deduplicate records using the fancy built-in algorithm
* Export records to files
* Directly update a Solr index (used e.g. with VuFind)

# Installation 

See the accompanying INSTALL file for short installation instructions.

# Usage 

Here are some basic instructions for using RecordManager. First of all, the general settings are entered in conf/recordmanager.ini and all data sources are defined in conf/datasources.ini. 

The logging facility in RecordManager can send email alerts when fatal errors occur (configured in recordmanager.ini). This helps monitor the system when processes are run in unattended mode (e.g. from crontab).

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

When harvesting is done, deduplication can be run:

    php manage.php --func=deduplicate

Deduplication will go through all data sources with dedup=true in their settings and create deduplication keys for the records. Deduplication keys can be used to e.g. group the records during search, or a custom export routine that combines the records could be created.

If normalization rules are changed, normalization can be re-executed without harvesting records anew:

    php manage.php --func=renormalize --source=datasource

When all is done, let's update the Solr index with any new, changed or deleted records:

    php manage.php --func=updatesolr

By default, RecordManager tracks last Solr update date and only processes new changes. --from parameter can be used to force processing from a given date (e.g. --from=2011-01-01).

# Data Source Settings

# Command Line Functions

# Additional Information

Installing MongoDB on MAMP in Mac OS X: http://www.davidgolding.net/mongodb/installing-mongodb-on-mamp-1-9-5.html