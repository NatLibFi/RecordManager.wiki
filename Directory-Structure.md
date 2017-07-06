# Directory Structure

RecordManager directory structure is comprised of the base directory and a few subdirectories. The base directory contains the scripts that are used to drive RecordManager functions. See the [Command Line Reference](Command-Line) for more information on the command line tools. The subdirectories serve different functions:

<table>
  <tr>
    <td>src</td>
    <td>The PHP classes including drivers for different record formats</td>
  </tr>
  <tr>
    <td>conf</td>
    <td>All configuration files</td>
  </tr>
  <tr>
    <td>dbscripts</td>
    <td>Database structure initialization scripts</td>
  </tr>
  <tr>
    <td>mappings</td>
    <td>Field value mapping files</td>
  </tr>
  <tr>
    <td>transformations</td>
    <td>XSL transformations and their accompanying files</td>
  </tr>
</table>

See [Record Drivers](Record-Drivers) for more information on how the record drivers work.