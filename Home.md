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

Data source settings can be divided to two categories, the OAI-PMH settings and RecordManager settings.

## OAI-PMH Settings

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>url</td>
    <td>OAI-PMH provider base URL</td>
  </tr>
  <tr>
    <td>set</td>
    <td>Identifier of a set to harvest (normally found in the setSpec tag of an OAI-PMH ListSets response).  Omit this setting to harvest all records.</td>
  </tr>
  <tr>
    <td>metadataPrefix</td>
    <td>Format to harvest. The default is oai_dc.</td>
  </tr>
  <tr>
    <td>idSearch[] and idReplace[]</td>
    <td>Can be used to manipulate record ID's with regular expression.</td>
  </tr>
  <tr>
    <td>injectDate</td>
    <td>Can be set to an XML tag name in order to inject the datestamp of the record into the harvested metadata (enclosed in the specified tag)</td>
  </tr>
  <tr>
    <td>injectId</td>
    <td>Can be set to an XML tag name in order to inject the ID of the record into the harvested metadata (enclosed in the specified tag).</td>
  </tr>
  <tr>
    <td>injectSetName</td>
    <td>Can be set to an XML tag name in order to inject the setName value of the record into the harvested metadata (enclosed in the specified tag).</td>
  </tr>
  <tr>
    <td>injectSetSpec</td>
    <td>Can be set to an XML tag name in order to inject the setSpec value of the record into the harvested metadata (enclosed in the specified tag).</td>
  </tr>
  <tr>
    <td>dateGranularity</td>
    <td>dateGranularity is the granularity used by the server for representing dates. This may be "YYYY-MM-DDThh:mm:ssZ," "YYYY-MM-DD" or "auto" (to query the server for details).  The default is "auto."</td>
  </tr>
  <tr>
    <td>harvestedIdLog</td>
    <td>Can be set to a filename for a text file where IDs of all non-deleted harvested records are written.</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Can be set to true in order to log more detailed output while harvesting; this may be useful for troubleshooting purposes, but it defaults to false.</td>
  </tr>
</table>

## RecordManager Settings


# Command Line Functions

# Additional Information

Installing MongoDB on MAMP in Mac OS X: http://www.davidgolding.net/mongodb/installing-mongodb-on-mamp-1-9-5.html