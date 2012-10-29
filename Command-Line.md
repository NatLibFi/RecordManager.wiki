# Command Line Reference

All the command line programs should report their activities and end with a summary. If a program ends abruptly without an error or success message, see the PHP error log for any errors, or try to run the program with the --verbose parameter to see more verbose output on its activity.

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

Command to run: php manage.php --func=...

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
        <tr>
          <td>dump</td>
          <td>Display the contents of a single record</td>
        </tr>
        <tr>
          <td>deletesource</td>
          <td>Delete all records of the given data source from the database</td>
        </tr>
        <tr>
          <td>deletesolr</td>
          <td>Delete all records of the given data source from the Solr index/td>
        </tr>
      </table>
</td>
  </tr>
  <tr>
    <td>source</td>
    <td>The data source id (section name or idPrefix in datasources.ini) if processing is to be run for a single data source only (mandatory for deletesource and deletesolr)</td>
  </tr>
  <tr>
    <td>all</td>
    <td>deduplicate: run deduplication for all records regardless of whether they are marked as waiting for processing<br>
updatesolr: Import all records regardless of last update date</td>
  </tr>
  <tr>
    <td>from</td>
    <td>updatesolr: override the stored date of last Solr index update (any format that strtotime understands or yyyy-mm-dd to avoid any ambiguity). <strong>Note: record timestamps are stored in UTC time zone.</strong></td>
  </tr>
  <tr>
    <td>single</td>
    <td>deduplicate, updatesolr, dump: Process only a single record, useful for testing. Include prefix in the ID (e.g. --single=samplesource.123)</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Print verbose output (for debugging purposes)</td>
  </tr>
  <tr>
    <td>nocommit</td>
    <td>Do not ask Solr to commit changes at the end (useful especially for debugging purposes as commit takes some time)</td>
  </tr>
</table>

## Export

The export program can be used to export data from the RecordManager database.

Command to run: php export.php --file=filename --deleted=deleted_ids --from=2012-01-01

<table>
  <tr>
    <td>file</td>
    <td>File to write the records to. Any existing file will be overwritten. --file=- can be used along with --quiet for using stdout with piping to further processing</td>
  </tr>
  <tr>
    <td>deleted</td>
    <td>File where ID's of any deleted records are written (one per line)</td>
  </tr>
  <tr>
    <td>from</td>
    <td>Date since last export so that only changes are exported.</td>
  </tr>
  <tr>
    <td>quiet</td>
    <td>Disable progress reports and any other messages</td>
  </tr>
  <tr>
    <td>skip</td>
    <td>Skip can be used to jump over x records per a single exported record to create a subset of records from the data source.</td>
  </tr>
  <tr>
    <td>single</td>
    <td>Export only a single record, useful for testing. Include prefix in the ID (e.g. --single=samplesource.123)</td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Print verbose output (for debugging purposes)</td>
  </tr>
</table>