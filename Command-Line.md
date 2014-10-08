# Command Line Reference

All the command line programs should report their activities and end with a summary. If a program ends abruptly without an error or success message, see the PHP error log for any errors, or try to run the program with the `--verbose` parameter to see more verbose output on its activity.

Configuration parameters can be changed on the fly with the `--config` switch, e.g.
`php manage.php --func=updatesolr --config.Solr.update_url=http://localhost:8983/solr/update`

## Import

The import program can be used to import files containing metadata records into the RecordManager database.

Command to run: `php import.php --file=filename --source=xyz ...`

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
  <tr>
    <td>lockfile</td>
    <td>If specified, RecordManager will use the lock file to avoid running multiple tasks in parallel. Useful when an impport task is scheduled regularly, and there's no certainty that the previous task is completed before the next one is scheduled.</td>
  </tr>
</table>

## Harvest

The harvest program can be used to run harvesting from OAI-PMH data sources.

Command to run: `php harvest.php --source=xyz ...`

Parameters:
<table>
  <tr>
    <td>source</td>
    <td>The data source id (section name or idPrefix in datasources.ini) or * if harvesting is to be run for all data sources that have url defined. You can also enter multiple sources by separating them with a comma.</td>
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
  <tr>
    <td>reharvest[=date]</td>
    <td>Perform a reharvesting, that will mark deleted all records that are not received during the harvesting. Also implies --all. Useful when an OAI-PMH data source or harvesting settings have changed so that a different set of records is available. You can also specify the date and time to be used as baseline instead of harvesting start moment e.g. if harvesting was previously interrupted.</td>
  </tr>
  <tr>
    <td>lockfile</td>
    <td>If specified, RecordManager will use the lock file to avoid running multiple tasks in parallel. Useful when e.g. harvesting task is scheduled regularly, and there's no certainty that the previous task is completed before the next one is scheduled.</td>
  </tr>
</table>

## Management

The management program can be used to run renormalization, deduplication and Solr update process.

Command to run: `php manage.php --func=...`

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
          <td>markdeleted</td>
          <td>Mark all records from the given data source deleted. This is a soft delete that can be gracefully handled by a subsequent solrupdate.</td>
        </tr>
        <tr>
          <td>deletesource</td>
          <td>Delete all records of the given data source from the database. Note that this may leave some dangling dedup records behind, so an updatesolr run may be needed after subsequent reharvesting or deletesolr.</td>
        </tr>
        <tr>
          <td>deletesolr</td>
          <td>Delete all records of the given data source from the Solr index</td>
        </tr>
        <tr>
          <td>optimizesolr</td>
          <td>Optimize the Solr index. Do not use unless you know what you're doing (see http://wiki.apache.org/solr/UpdateXmlMessages#A.22commit.22_and_.22optimize.22).</td>
        </tr>
        <tr>
          <td>count</td>
          <td>Count the number of distinct occurrences of a string in a Solr field. Specify the field to count with the --field parameter. You can also specify --mapped so that the counting process runs the records through any mapping procedures.</td>
        </tr>
        <tr>
          <td>updategeocoding</td>
          <td>Update the geocoding table according to locations listed in a file specified by the --file parameter). See [Geocoding](Geocoding) for more information.</td>
        </tr>
        <tr>
          <td>resimplifygeocoding</td>
          <td>Resimplify the geocoding table according to current config rules. Simplification is done during updategeocoding, but if the rules are changed, simplification needs to be done again. See [Geocoding](Geocoding) for more information.</td>
        </tr>
        <tr>
          <td>checkdedup</td>
          <td>Check dedup records and verify they are correct (no dangling references etc.)</td>
        </tr>
        <tr>
          <td>comparesolr</td>
          <td>Just like updatesolr, but instead of updating the index, compare the records to be updated to what already is in the index and report all differences. Useful for verifying changes when a record driver, mapping or transformation has been changed.</td>
        </tr>
        <tr>
          <td>dumpsolr</td>
          <td>Just like updatesolr, but dumps the Solr update requests to files instead of sending them to Solr.</td>
        </tr>
      </table>
</td>
  </tr>
  <tr>
    <td>source</td>
    <td>The data source id (section name or idPrefix in datasources.ini) if processing is to be run for a single data source only (mandatory for deletesource and deletesolr). Multiple data sources can be specified as a comma-separated list.</td>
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
  <tr>
    <td>field</td>
    <td>count: Field to analyze with the count function</td>
  </tr>
  <tr>
    <td>mapped</td>
    <td>count: If specified, any mappings are applied to the records before counting</td>
  </tr>
  <tr>
    <td>file</td>
    <td>updategeocoding: File containing locations to be geocoded (can be created with e.g. the count function, though the counts need to be stripped out first)</td>
  </tr>
  <tr>
    <td>force</td>
    <td>deletesolr: force data source deletion even when deduplication is enabled</td>
  </tr>
  <tr>
    <td>config.section
.name=value</td>
    <td>Temporarily override a configuration setting</td>
  </tr>
  <tr>
    <td>lockfile</td>
    <td>If specified, RecordManager will use the lock file to avoid running multiple tasks in parallel. Useful when e.g. index updates are scheduled regularly, and there's no certainty that the previous update is completed before the next one is scheduled.</td>
  </tr>
  <tr>
    <td>comparelog</td>
    <td>comparesolr: A log file to use when comparing records with the ones in Solr</td>
  </tr>
  <tr>
    <td>dumpprefix</td>
    <td>dumpsolr: File name prefix (may include a path) to be used when dumping Solr update requests to files</td>
  </tr>
</table>

## Export

The export program can be used to export data from the RecordManager database.

Command to run: `php export.php --file=filename`

<table>
  <tr>
    <td>file</td>
    <td>File to write the records to. Any existing file will be overwritten. --file=- can be used along with --quiet for using stdout with piping to further processing</td>
  </tr>
  <tr>
    <td>deleted</td>
    <td>File where IDs of any deleted records are written (one per line)</td>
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
    <td>source</td>
    <td>A data source id (section name or idPrefix in datasources.ini) that can be specified to export only a single data source</td>
  </tr>
  <tr>
    <td>single</td>
    <td>Export only a single record. Useful for testing. Include prefix in the ID (e.g. --single=samplesource.123)</td>
  </tr>
  <tr>
    <td>xpath</td>
    <td>Export only records matching an XPath expression to e.g. dump records containing a specific field. E.g. to find MARC records that have a 740 field:<br> 
php export.php --file=- --xpath=//datafield[@tag='740']<br>
<br>
Match the field contents:<br>
php export.php --file=- --xpath="//datafield[@tag='740']/subfield[@code='a' and text()='In the land of the crane']"
    </td>
  </tr>
  <tr>
    <td>verbose</td>
    <td>Print verbose output (for debugging purposes)</td>
  </tr>
</table>