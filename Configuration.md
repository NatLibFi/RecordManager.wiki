# Configuration

RecordManager configuration can be divided to two categories, the general RecordManager settings and data source 
settings. OAI-PMH settings and RecordManager settings.

## General Settings

## Data Source Settings

Data Source settings are further divided into two categories. The first category of settings is used for all data sources, and the second one is specific to OAI-PMH harvesting. 

### Common Settings

<table>
  <tr>
    <th>Setting</th>
    <th>Description</th>
  </tr>
; institution			
; recordXPath           xpath expression used when loading records from a file to identify a single record (e.g. //record)
; format				Record format in RecordManager
; oaipmhTransformation  Transformation to be applied to the OAI-PMH responses (e.g. to strip namespaces)
; preTransformation     Transformation to be applied to files to be imported (e.g. to strip namespaces)
; recordSplitter        Transformation used to split records in import or OAI-PMH harvest
; normalization			XSL Transformation to be applied to each record (optional)
; dedup                 Whether to dedup records in this set
; solrTransformation	XSL Transformation for solr updates (required for other than marc format)
; componentParts        How to handle component parts:
;                         as_is                No special handling
;                         merge_all            Merge all component parts to their host records
;                         merge_non_articles   Merge to host record unless article (including e-journal articles)
;                         merge_non_earticles  Merge to host record unless e-journal article

  <tr>
    <td>institution</td>
    <td>The institution code mapped to the source. Institution code is used to identify the source during operations, and the code is also prepended to any ID's to make them unique.</td>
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
    <td>How component parts, if any, are handled in the data source during load to Solr:<br>
as_is                No special handling (default)<br>
merge_all            Merge all component parts to their host records<br>
merge_non_articles   Merge to host record unless article (including e-journal articles)<br>
merge_non_earticles  Merge to host record unless e-journal article<br>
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



