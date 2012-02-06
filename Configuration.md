# Configuration

RecordManager configuration can be divided to two categories, the OAI-PMH settings and RecordManager settings.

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