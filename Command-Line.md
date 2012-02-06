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
    <td>The data source id (section name or idPrefix in datasources.ini) or * if harvesting is to be run for all data sources that have url defined.</td>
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

## Export