# Configuration

RecordManager configuration can be divided to two categories, the general RecordManager settings and data source 
settings. OAI-PMH settings and RecordManager settings. The default distribution contains sample configuration files in the conf directory. They need to be copied from datasources.ini.sample to datasources.ini and recordmanager.ini.sample to recordmanager.ini.

## General Settings

General settings are in recordmanager.ini.

### Site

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
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
</table>


### Mongo

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
</table>

### Solr

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
</table>

### Log

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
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
    <td>format</td>
    <td>Record format in RecordManager (e.g. dc, ead, lido or marc)</td>
  </tr>
  <tr>
    <td>preTransformation</td>
    <td>Optional transformation to be applied to files to be imported (just the name of the xsl file in transformations directory, e.g. to strip namespaces)</td>
  </tr>
  <tr>
    <td>recordSplitter</td>
    <td>Optional transformation used to split records in import or OAI-PMH harvest (just the name of the xsl file in transformations directory)</td>
  </tr>
  <tr>
    <td>normalization</td>
    <td>Optional XSL Transformation to be applied to each record. Points to a properties file in transformations directory.</td>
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
</table>

### OAI-PMH Settings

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
  <tr>
    <td>oaipmhTransformation</td>
    <td>An XSL transformation that is applied to OAI-PMH responses before they are processed (just the name of the xsl file in the transformations directory, e.g. to strip namespaces). </td>
  </tr>
</table>



