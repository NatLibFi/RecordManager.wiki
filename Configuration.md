# Configuration

RecordManager configuration can be divided to two categories, the general RecordManager settings and data source settings. The default distribution contains sample configuration files in the conf directory. They need to be copied from datasources.ini.sample to datasources.ini and recordmanager.ini.sample to recordmanager.ini.

## General Settings

General settings are in recordmanager.ini.

### Site

This section contains general settings.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>timezone</td>
    <td>Local time zone used to convert date stamps to/from OAI-PMH providers.</td>
  </tr>
  <tr>
    <td>abbreviations</td>
    <td>Name of a file containing abbreviations. When removing trailing periods, any abbreviations are left intact.</td>
  </tr>
  <tr>
    <td>full_title_prefixes</td>
    <td>Name of a file containing title prefixes. If a title starts with a listed title prefix, it will not be shortened in title_keys (for deduplication). Add frequently found titles, such as "visual approach chart" to the list</td>
  </tr>
  <tr>
    <td>articles</td>
    <td>Name of a file containing articles that should be removed from the beginning of a title for sorting.</td>
  </tr>
  <tr>
    <td>dedup_handler</td>
    <td>Name of the class and .php file containing the methods for handling record deduplication. Default is DedupHandler, which can be subclassed for modifications and the subclass specified here.</td>
  </tr>
</table>

### Harvesting

This section contains settings controlling OAI-PMH harvesting.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>max_tries</td>
    <td>Number of attempts to fetch data from the OAI-PMH provider. Default is 5.</td>
  </tr>
  <tr>
    <td>retry_wait</td>
    <td>Wait time between request attempts in seconds. Default is 30.</td>
  </tr>
</table>


### Mongo

This section specifies how to connect to the Mongo database.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>url</td>
    <td>Mongo connection string in format mongodb:///tmp/mongodb-27017.sock (preferred) or mongodb://username:password@server. In a typical default installation with Mongo residing on the same server, username and password are not needed, and mongodb:///tmp/mongodb-27017.sock can be used. <strong>Using unix sockets provide a significant performance advantage over TCP/IP.</strong></td>
  </tr>
  <tr>
    <td>database</td>
    <td>Mongo database to be used</td>
  </tr>
  <tr>
    <td>counts</td>
    <td>Whether to fetch counts from the Mongo database when processing records. Defaults to false because fetching counts can be slow in a large database, but setting this to true gives more feedback during operations.</td>
  </tr>
  <tr>
    <td>compress_records</td>
    <td>Whether to compress record metadata when it is stored in MongoDB. Compression/decompression increases CPU usage slightly but is offset by reduced disk space and I/O demand. Compression is enabled by default. Turn off if you use TokuMX instead of MongoDB (TokuMX has built-in compression).</td>
  </tr>
</table>

### Solr

This section contains settings used when running the direct Solr updates from RecordManager. These settings are not needed if updatesolr function is not used. Note that RecordManager uses the JSON update method which requires a fairly recent Solr version, and in some cases that the method be enabled separately. See http://wiki.apache.org/solr/UpdateJSON for more information.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>update_url</td>
    <td>The url used for the JSON update in Solr</td>
  </tr>
  <tr>
    <td>max_commit_interval</td>
    <td>Maximum number of record updates to send to Solr between commits. Note that Solr also has settings for automatic commit that may override this and cause more frequent commits. Committing changes means that the updated version of the search index is brought online, which requires some resources for warmup etc. Therefore it is recommended to keep the commit interval at a fairly high value. A commit is always done at the end of the Solr update process regardless of this setting.</td>
  </tr>
  <tr>
    <td>username</td>
    <td>User name if basic http authentication is required to connect to the Solr index for update</td>
  </tr>
  <tr>
    <td>password</td>
    <td>Password if basic http authentication is required to connect to the Solr index for update</td>
  </tr>
  <tr>
    <td>background_update</td>
    <td>Number of background tasks to be used for making Solr http calls. Can improve indexing performance as batches of records can be created and sent to Solr in parallel. Disabled (0) by default. Requires the pcntl extension in PHP.</td>
  </tr>
  <tr>
    <td>threaded_merged_record_update</td>
    <td>Whether merged record update is run in parallel with individual record update. Default is false. Enabling this setting may speed up indexing as server resources are utilized by two processes instead of one (especially when Solr is running on a separate server). Note that this effectively doubles background_update value as long the two processes run in parallel. Requires the pcntl extension in PHP.</td>
  </tr>
  <tr>
    <td>max_update_tries</td>
    <td>Maximum number of tries to send an update to Solr. Default is 15.</td>
  </tr>
  <tr>
    <td>update_retry_wait</td>
    <td>Wait time between Solr update request attempts in seconds. Default is 60.</td>
  </tr>
  <tr>
    <td>merge_records</td>
    <td>If true, a merged record is created for duplicate records. This merged record is indexed alongside normal records. The merged record is marked with field merged_boolean=true and the normal records belonging to it with merged_child_boolean=true. This allows the merged child records to be excluded from search results, and replacing the merged record in result list with the appropriate original record (requires that VuFind support this. Support is included since VuFind 2.2, but for VuFind 1.x see <a href="http://github.com/KDK-Alli/NDL-VuFind/blob/master/web/sys/Solr.php">sys/Solr.php</a> for our customization).</td>
  </tr>
  <tr>
    <td>merged_fields</td>
    <td>A comma-separated list of multivalued fields to be added to the merged records. Default contains normal VuFind multivalued fields.
  </tr>
  <tr>
    <td>single_fields</td>
    <td>A comma-separated list of single-valued fields to be added to the merged records. Default contains normal VuFind single-valued fields apart from fullrecord. For single-valued fields only the first occurrence is taken.</td>
  </tr>
  <tr>
    <td>suffixed_merged_fields</td>
    <td>A comma-separated list of merged fields to which the data source id is appended. Default is empty.</td>
  </tr>
  <tr>
    <td>ignore_in_comparison</td>
    <td>A comma-separated list of fields that are ignored in comparesolr function.</td>
  </tr>
  <tr>
    <td>format_in_allfields</td>
    <td>Whether the format (e.g. "Book") should be added to allfields. Default is false.
  </tr>
  <tr>
    <td>unicode_normalization_form</td>
    <td>Unicode normalization form to use. Valid values: NFC, NFD, NFKC and NFKD. See e.g. [http://en.wikipedia.org/wiki/Unicode_equivalence#Normalization](http://en.wikipedia.org/wiki/Unicode_equivalence#Normalization) for more information.</td>
  </tr>
</table>

### OAI-PMH

These settings are specific to the OAI-PMH provider. It is not a mandatory part of RecordManager, but with it RecordManager can be used as an OAI-PMH aggregator. See [Setting up the OAI-PMH Provider](Setting-up-the-OAI-PMH-Provider) for more information on setting up the OAI-PMH provider.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>repository_name</td>
    <td>Name of the repository displayed in the Identify response</td>
  </tr>
  <tr>
    <td>base_url</td>
    <td>Base url of the provider (e.g. http://x.y.z/oai-pmh with the default configuration)</td>
  </tr>
  <tr>
    <td>admin_email</td>
    <td>Email address displayed in the Identify response</td>
  </tr>
  <tr>
    <td>result_limit</td>
    <td>Limit of results per single response (additional results are requested with a resumptionToken)</td>
  </tr>
  <tr>
    <td>format_definitions</td>
    <td>File that contains the descriptions of the available metadata formats</td>
  </tr>
  <tr>
    <td>set_definitions</td>
    <td>File that contains the set definitions (for selective harvesting)</td>
  </tr>
  <tr>
    <td>transformation_to_[format]</td>
    <td>XSL transformation to be used for outputting records in the given [format] in OAI-PMH provider</td>
</table>

### Record Classes

These settings provide mappings between formats and the record classes used to process them. By default the class used is FormatRecord where Format is the record format with first letter capitalized. The section contains a list of key=value pairs, where key is the format and value is the class name (e.g. marc=MyOwnMarcRecord). An example of creating a custom record class that can override or add functionality to the original one can be found in classes/NdlEadRecord.php.

### Geocoding

These settings control how geocoding is done. See [Geocoding](Geocoding) for more information on how geocoding works.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>geocoder</td>
    <td>The geocoder to use. Only NominatimGeocoder is provided out of box.</td>
  </tr>
  <tr>
    <td>delay</td>
    <td>Delay in milliseconds between requests when using NominatimGeocoder. Set to at least 1000 when using OpenStreetMap's servers.</td>
  </tr>
  <tr>
    <td>url</td>
    <td>Address of Nominatim server</td>
  </tr>
  <tr>
    <td>email</td>
    <td>Your email address. Mandatory when using OpenStreetMap's servers.</td>
  </tr>
  <tr>
    <td>preferred_area</td>
    <td>Rectangle defining the preferred area for matches (can be copied from http://nominatim.openstreetmap.org/)</td>
  </tr>
  <tr>
    <td>simplification_tolerance</td>
    <td>Tolerance initially used for simplification if polygon has more than simplification_max_length elements. 0 is no-op, 0.001 is a good starting point and higher fractions result in polygons with less elements. See e.g. http://gis.stackexchange.com/questions/11910/meaning-of-simplifys-tolerance-parameter for more information.</td>
  </tr>
  <tr>
    <td>simplification_max_length</td>
    <td>Maximum number of elements in a polygon. If exceeded, the polygon is simplified using simplification_tolerance. If still exceeded, simplification_tolerance is doubled until the number of elements is low enough or 100 tried are exceeded.</td>
  </tr>
  <tr>
    <td>solr_field</td>
    <td>Solr field where polygon data is stored. Must use the SpatialRecursivePrefixTreeFieldType field type</td>
  </tr>
  <tr>
    <td>important_threshold</td>
    <td>Threshold governing whether a location is considered important. If such a location is found, locations with lower importance are ignored. Default is 0.9.</td>
  </tr>
</table>  

### Log

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>log_file</td>
    <td>File where RecordManager writes its log</td>
  </tr>
  <tr>
    <td>log_level</td>
    <td>The level of information written to the log file. It is recommended to keep this at least at level 2, and level 3 is also safe for production use, but level 4 might cause the log file size to increase rapidly.
      <table>
        <tr>
          <td>4</td>
          <td>Debug, the most verbose level</td>
        </tr>
        <tr>
          <td>3</td>
          <td>Info, some extra information in addition to errors and warnings</td>
        </tr>
        <tr>
          <td>2</td>
          <td>Warning, only errors and warning messages</td>
        </tr>
        <tr>
          <td>1</td>
          <td>Error, only errors are logged</td>
        </tr>
        <tr>
          <td>0</td>
          <td>Fatal, only fatal errors that prevent continuing the current function are logged</td>
        </tr>
      </table>
</td>
  </tr>
  <tr>
    <td>error_email</td>
    <td>An optional email address, or a comma-separated list of email addresses, where a message is sent if any fatal errors are encountered</td>
  </tr>
</table>


## Data Source Settings

Data Source settings are further divided into two categories. The first category of settings is used for all data sources, and the second one is specific to OAI-PMH harvesting. All data source settings always belong to a section that identifies the data source. The section name is is used as the "source" parameter in the command line programs.

### Common Settings

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>idPrefix</td>
    <td>By default the section name in datasources.ini is used as an identifier prefix for the institution. idPrefix can be used to override this e.g. in case multiple OAI-PMH sets need to be harvested from the same data source (which requires multiple uniquely named sections in datasources.ini).</td>
  </tr>
  <tr>
    <td>institution</td>
    <td>The institution code mapped to the data source. Used e.g. to fill an organization field in the Solr index.</td>
  </tr>
  <tr>
    <td>recordXPath</td>
    <td>An xpath expression used when loading records from a file to identify a single record (e.g. //record)</td>
  </tr>
  <tr>
    <td>oaiIDXPath</td>
    <td>An xpath expression used when loading records from a file to find record's OAI ID, if it's present in the file (typically when importing a file containing an OAI-PMH listRecords response). Relative to recordXPath (e.g. ../../header/identifier).</td>
  </tr>
  <tr>
    <td>format</td>
    <td>Record format in RecordManager (e.g. dc, ead, lido or marc)</td>
  </tr>
  <tr>
    <td>preTransformation</td>
    <td>Optional transformation to be applied to files to be imported (just the name of the xsl file in transformations directory, e.g. to strip namespaces)</td>
  </tr>
  <tr>
    <td>recordSplitter</td>
    <td>Optional XSL transformation or PHP class used to split records in import or OAI-PMH harvest (just the name of the xsl file in transformations directory). See classes/EadSplitter.php for an example implementation of a PHP-based splitter or transformations/EadSplit.xsl for an example of XSL transformation. Specify only the .xsl or .php file name without path.</td>
  </tr>
  <tr>
    <td>normalization</td>
    <td>Optional XSL Transformation to be applied to each record. Points to a properties file in transformations directory (enter only the file name, no path). The properties file further defines the actual XSL transformation and any PHP-based helper functions or classes used in the transformation.</td>
  </tr>
  <tr>
    <td>solrTransformation</td>
    <td>XSL Transformation to be used when converting a record for import to Solr. Must be specified if the record driver does not provide a usable toSolrArray method. Points to a properties file in transformations directory.</td>
  </tr>
  <tr>
    <td>dedup</td>
    <td>Whether this data source needs deduplication (true/false, defaults to false)</td>
  </tr>
  <tr>
    <td>keepMissingHierarchyMembers</td>
    <td>Whether members of a hierarchical record not present in an imported or harvested records are kept and not deleted (true/false, defaults to false). Normally it is assumed that an imported hierarchical record contains all the child records, and those not present anymore need to be deleted, but if a record hierarchy is imported in multiple parts, this setting can be enabled to keep the previously imported parts intact. The downside is that another way to handle any deletions (e.g. OAI-PMH harvest with the [[reharvest|Command-Line#harvest]] parameter) is needed.
    </td>
  </tr>
  <tr>
    <td>componentParts</td>
    <td>How component parts, if any, are handled in the data source during load to Solr:
        <table>
          <tr>
            <td>as_is</td>
            <td>No special handling (default)</td>
          </tr>
          <tr>
            <td>merge_all</td>
            <td>Merge all component parts to their host records</td>
          </tr>
          <tr>
            <td>merge_non_articles</td>
            <td>Merge to host record unless article (including e-journal articles)</td>
          </tr>
          <tr>
            <td>merge_non_earticles</td>
            <td>Merge to host record unless e-journal article</td>
          </tr>
        </table>
</td>
  </tr>
  <tr>
    <td>indexMergedParts</td>
    <td>Whether to index merged component parts also separately with hidden_component_boolean field set to true. Defaults to true.</td>
  </tr>
  <tr>
    <td>{field}_mapping</td>
    <td>A mapping file in mappings directory to be used to map values of {field} when updating Solr index. Useful for e.g. mapping multiple location codes to one. The mapping file is a simple .ini-style file where on the left side of an equals sign is the original value and on the right side the resulting value. Mappings are case-sensitive, and if multiple values in a multivalued field map to same result, only one is kept. There is a simple example mapping file in the mappings directory.<br>
    There are a couple of special mapping strings that can be used to provide default values:<br>
    <pre>
; A default value of xyz is used if none of the other strings match
##default = xyz
; A default for singlevalued field where no original value exists
##empty = xyz
; A default for multivalued field where no original value exists
##emptyarray = xyz
</pre>
</td>
  </tr>
  <tr>
    <td>institutionInBuilding</td>
    <td>How institution is converted to building field:
        <table>
          <tr>
            <td>default</td>
            <td>Use institution setting from datasources.ini</td>
          </tr>
          <tr>
            <td>"none"</td>
            <td>No mapping. Note that due to PHP ini file handling, the quotes are required</td>
          </tr>
          <tr>
            <td>driver</td>
            <td>Use whatever the record driver provided in institution field</td>
          </tr>
          <tr>
            <td>source</td>
            <td>Use source id</td>
          </tr>
          <tr>
            <td>institution/source</td>
            <td>Use institution and source id separated with a slash</td>
          </tr>
        </table>
</td>
  </tr>
  <tr>
    <td>extraFields[]</td>
    <td>An array of static fields to add to each record when sending them to solr. Format is fieldname:value, e.g.<br>
<pre>    
extraFields[] = building:mainLibrary
extraFields[] = sector_str_mv:library
</pre>
    </td>
  </tr>
  <tr>
    <td>driverParams[]</td>
    <td>An array of driver-specific parameters that control driver behavior. Format is fieldname:value, e.g.<br>
<pre>    
driverParams[] = "holdingsInBuilding:true"
</pre>
    </td>
  </tr>
  <tr>
    <td>enrichments[]</td>
    <td>An array of enrichment classes to use for the records, e.g.<br>
<pre>    
enrichments[] = "MarcOnkiLightEnrichment"
</pre>
    </td>
  </tr>

</table>

### OAI-PMH Specific Settings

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
    <td>dateGranularity</td>
    <td>dateGranularity is the granularity used by the server for representing dates. This may be "YYYY-MM-DDThh:mm:ssZ," "YYYY-MM-DD" or "auto" (to query the server for details).  The default is "auto."</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Can be set to true in order to log more detailed output while harvesting; this may be useful for troubleshooting purposes, but it defaults to false.</td>
  </tr>
  <tr>
    <td>debugLog</td>
    <td>Can be set to a file where all the OAI-PMH requests and responses are written. There is also a splitlog.php utility that can be used to split the responses from the debug log so that they can be reloaded with the import program. This is especially useful when testing record splitters.</td>
  </tr>
  <tr>
    <td>oaipmhTransformation</td>
    <td>An XSL transformation that is applied to OAI-PMH responses before they are processed (just the name of the xsl file in the transformations directory, e.g. to strip namespaces). </td>
  </tr>
</table>

### MetaLib IRD Harvest Specific Settings

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>type</td>
    <td>Only valid value is metalib. This tells RecordManager to harvest from X-Server instead of OAI-PMH.</td>
  </tr>
  <tr>
    <td>url</td>
    <td>MetaLib X-Server address</td>
  </tr>
  <tr>
    <td>xUser</td>
    <td>User name for X-Server login</td>
  </tr>
  <tr>
    <td>xPassword</td>
    <td>Password for X-Server login</td>
  </tr>
  <tr>
    <td>query</td>
    <td>X-Server source_locate query used to identify records to be harvested (e.g. "WIN=INSTITUTE")</td>
  </tr>
</table>

See [MetaLib documentation at EL Commons](http://www.exlibrisgroup.org/display/MetaLibOI/source_locate) for more information on the X-Server call used and the syntax used in query (locate_command).

### SFX KB Harvest Specific Settings

SFX KB harvest is actually "fetch export files and import them". SFX export files are fetched according to their time stamps and processed in RecordManager.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>type</td>
    <td>Only valid value is sfx. This tells RecordManager to harvest SFX exports via HTTP.</td>
  </tr>
  <tr>
    <td>url</td>
    <td>HTTP address of the export directory on the SFX server</td>
  </tr>
  <tr>
    <td>filePrefix</td>
    <td>File name prefix used to distinquish the files to be processed from any other export files</td>
  </tr>
</table>

The SFX harvest requires that an SFX export be scheduled to run on the SFX server and the results exposed via the proxy Apache on the SFX server. See [Harvesting SFX Objects](Harvesting SFX Objects) for information on how to set up the SFX side.

### MetaLib CKB Harvest Specific Settings

MetaLib CKB harvest is actually "fetch export files and import them". MetaLib export files are fetched according to their time stamps and processed in RecordManager.

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>type</td>
    <td>Only valid value is metalib_export. This tells RecordManager to harvest MetaLib exports via HTTP.</td>
  </tr>
  <tr>
    <td>url</td>
    <td>HTTP address of the export directory on the MetaLib server. Remember to include trailing slash.</td>
  </tr>
  <tr>
    <td>filePrefix</td>
    <td>File name prefix used to distinquish the files to be processed from any other export files</td>
  </tr>
  <tr>
    <td>fileSuffix</td>
    <td>File name suffix used to distinquish the files to be processed from any other export files</td>
  </tr>
</table>

The MetaLib export harvest requires that a MetaLib export be scheduled to run on the MetaLib server and the results exposed via Apache. See [Harvesting MetaLib CKB Export](Harvesting MetaLib CKB Export) for information on how to set up the MetaLib side.