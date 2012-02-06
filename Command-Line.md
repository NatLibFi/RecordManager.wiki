# Command Line Reference

## Import

The import program can be used to import files containing metadata records into the RecordManager database.

Command to run: php import.php --file=filename --source=xyz ...

Parameters:
<table>
  <tr>
    <td>file</td>
    <td>Name of the file to import</td>
  </tr>
  <tr>
    <td>source</td>
    <td>The data source id (section name or idPrefix in datasources.ini)</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Print verbose output (for debugging purposes)</td>
  </tr>
</table>

## Harvest

The harvest program can be used to run harvesting from OAI-PMH data sources.

Command to run: php harvest.php --source=xyz ...

Parameters:
<table>
  <tr>
    <td>source</td>
    <td>The data source id (section name or idPrefix in datasources.ini) or * if harvesting is to be run for all data sources that have url defined</td>
  </tr>
  <tr>
    <td>from</td>
    <td>Optional parameter to override stored start date of harvesting</td>
  </tr>
  <tr>
    <td>until</td>
    <td>Optional parameter to override stored end date of harvesting</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Print verbose output (for debugging purposes)</td>
  </tr>
  <tr>
    <td>override</td>
    <td>Optional parameter to start harvesting using a specific resumptionToken. Note that resumptionTokens might have a limited lifetime. Must not be used with --source=* parameter.</td>
  </tr>
</table>

## Management

The management program can be used to run renormalization, deduplication and Solr update process.

Command to run: php harvest.php --func=...

        echo "--func             renormalize|deduplicate|updatesolr\n";
        echo "--source           Source ID to process\n";
        echo "--all              Process all records regardless of their state (deduplicate)\n";
        echo "--from             Override the date from which to run the update (updatesolr)\n";
        echo "--single           Process only the given record id (deduplicate, updatesolr)\n";
        echo "--verbose          Enable verbose output for debugging\n\n";

<table>
  <tr>
    <td>func</td>
    <td>
      <table>
        <tr>
          <td>renormalize</td>
          <td>Run normalization again for the original data</td>
        </tr>
        <tr>
          <td>deduplicate</td>
          <td>Run deduplication for records that are marked for processing by harvest, import or renormalization</td>
        </tr>
        <tr>
          <td>updatesolr</td>
          <td>Update the Solr index with any records that don't need further processing</td>
        </tr>
      </table>
</td>
  </tr>
  <tr>
    <td>source</td>
    <td>The data source id (section name or idPrefix in datasources.ini) or * if processing is to be run for all data sources</td>
  </tr>
  <tr>
    <td>all</td>
    <td>deduplicate: run deduplication for all records regardless of whether they are marked as waiting for processing</td>
  </tr>
  <tr>
    <td>from</td>
    <td>updatesolr: override the stored date of last Solr index update (any format that strtotime understands or yyyy-mm-dd to avoid any ambiguity)</td>
  </tr>
  <tr>
    <td>single</td>
    <td>deduplicate, updatesolr: Process only a single record, useful for testing. Include prefix in the ID (e.g. --single=samplesource.123)</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Print verbose output (for debugging purposes)</td>
  </tr>
</table>

## Export