# Command Line Reference

All the command line programs should report their activities and end with a summary. If a program ends abruptly without an error or success message, see the PHP error log for any errors, or try to run the program with the `--verbose` parameter to see more verbose output on its activity.

Configuration parameters can be changed on the fly with the `--config` switch, e.g.
`php manage.php --func=updatesolr --config.Solr.update_url=http://localhost:8983/solr/update`

## Import

The import program can be used to import files containing metadata records into the RecordManager database.

Command to run: `php import.php --file=filename --source=xyz ...`

Parameters:

Name     | Description
:--------|:-----------
file     | Name of the file to import
source   | The data source id (section name or idPrefix in datasources.ini)
verbose  | Print verbose output (for debugging purposes)
lockfile | If specified, RecordManager will use the lock file to avoid running multiple tasks in parallel. Useful when an impport task is scheduled regularly, and there's no certainty that the previous task is completed before the next one is scheduled.

## Harvest

The harvest program can be used to run harvesting from OAI-PMH data sources.

Command to run: `php harvest.php --source=xyz ...`

Parameters:

Name     | Description
:--------|:-----------
source   | The data source id (section name or idPrefix in datasources.ini) or * if harvesting is to be run for all data sources that have url defined. You can also enter multiple sources by separating them with a comma.
from     | Optional parameter to override stored start date of harvesting
until    | Optional parameter to override stored end date of harvesting
verbose  | Print verbose output (for debugging purposes)
override | Optional parameter to start harvesting using a specific resumptionToken. Note that resumptionTokens might have a limited lifetime. Must not be used with --source=* parameter.</td>
reharvest[=date] | Perform a reharvesting, that will mark deleted all records that are not received during the harvesting. Also implies --all. Useful when an OAI-PMH data source or harvesting settings have changed so that a different set of records is available. You can also specify the date and time to be used as baseline instead of harvesting start moment e.g. if harvesting was previously interrupted.</td>
lockfile | If specified, RecordManager will use the lock file to avoid running multiple tasks in parallel. Useful when e.g. harvesting task is scheduled regularly, and there's no certainty that the previous task is completed before the next one is scheduled.

## Management

The management program can be used to run renormalization, deduplication and Solr update process.

Command to run: `php manage.php --func=...`

Functions (using the --func parameter):

Name         | Description
:------------|:-----------
renormalize  | Run normalization again for the original data
deduplicate  | Run deduplication for records that are marked for processing by harvest, import, renormalization or deletion
updatesolr   | Update the Solr index with any records that don't need further processing
dump         | Display the contents of a single record
markdeleted  | Mark all records from the given data source deleted. This is a soft delete that can be gracefully handled by a subsequent solrupdate.
deletesource | Delete all records of the given data source from the database. Read [Deleting a data source](Usage#deleting-a-data-source) before using this function.
deletesolr   | Delete all records of the given data source from the Solr index. Use only if deduplication is not used the for the data source. Otherwise see [Deleting a data source](Usage#deleting-a-data-source)
optimizesolr | Optimize the Solr index. Do not use unless you know what you're doing (see http://wiki.apache.org/solr/UpdateXmlMessages#A.22commit.22_and_.22optimize.22).
count        | Count the number of distinct occurrences of a string in a Solr field. Specify the field to count with the --field parameter. You can also specify --mapped so that the counting process runs the records through any mapping procedures.
updategeocoding | Update the geocoding table according to locations listed in a file specified by the --file parameter). See [Geocoding](Geocoding) for more information.</td>
resimplifygeocoding | Resimplify the geocoding table according to current config rules. Simplification is done during updategeocoding, but if the rules are changed, simplification needs to be done again. See [Geocoding](Geocoding) for more information.
checkdedup    | Check dedup records and verify they are correct (no dangling references etc.)
comparesolr   | Like updatesolr, but instead of updating the index, compare the records to be updated to what already is in the index and report all differences. Useful for verifying changes when a record driver, mapping or transformation has been changed.
dumpsolr      | Like updatesolr, but dumps the Solr update requests to files instead of sending them to Solr.

Parameters: 

Name         | Description
:------------|:-----------
source       | The data source id (section name or idPrefix in datasources.ini) if processing is to be run for a single data source only (mandatory for deletesource and deletesolr). Multiple data sources can be specified as a comma-separated list.
all          | deduplicate: Run deduplication for all records regardless of whether they are marked as waiting for processing
             | updatesolr: Import all records regardless of last update date
from         | updatesolr: override the stored date of last Solr index update (any format that strtotime understands or yyyy-mm-dd to avoid any ambiguity). *Note: record timestamps are stored in UTC time zone.*
single       | deduplicate, updatesolr, dump: Process only a single record, useful for testing. Include prefix in the ID (e.g. --single=samplesource.123)
verbose      | Print verbose output (for debugging purposes)
nocommit     | updatesolr: Do not ask Solr to commit changes at the end (useful especially for debugging purposes as commit takes some time)
field        | count: Field to analyze with the count function
mapped       | count: If specified, any mappings are applied to the records before counting
file         | updategeocoding: File containing locations to be geocoded (can be created with e.g. the count function, though the counts need to be stripped out first)
force        | deletesolr: force data source deletion even when deduplication is enabled
config.section.name=value | Temporarily override a configuration setting
lockfile     | If specified, RecordManager will use the lock file to avoid running multiple tasks in parallel. Useful when e.g. index updates are scheduled regularly, and there's no certainty that the previous update is completed before the next one is scheduled.
comparelog   | comparesolr: A log file to use when comparing records with the ones in Solr
dumpprefix   | dumpsolr: File name prefix (may include a path) to be used when dumping Solr update requests to files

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