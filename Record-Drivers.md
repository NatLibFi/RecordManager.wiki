# Record Drivers

Many RecordManager functions are based on record drivers that abstract many aspects of different formats. All record drivers are derived from the abstract BaseRecord class, which documents the required functionality. If deduplication or component part handling is not required, there are only a couple of methods that need to be implemented. See the BaseRecord.php file for comments, and other classes for examples.

## Customizing a Record Driver

While RecordManager is built to be as generic as possible, what's in the repository is pretty much tailored for use with VuFind (see http://vufind.org/). The idea is that there is a record driver for each format, and the drivers provide the necessary transformations to the Solr schema, whatever it is. There is, for instance, a DcRecord.php in classes directory, and in it a toSolrArray method that does the mapping from Dublin Core to the Solr schema. Alternatively it is possible to create an XSL transformation to do the job instead of PHP code (you can configure the transformation to be used by setting solrTransformation in datasources.ini), but it's quite a bit slower to run.

The format setting in datasources.ini specifies the record driver to be used. For example

    format = dc

makes RecordManager use DcRecord class for the format. It is recommended to create your own class based on the original record class (such as DcRecord.php). This makes updating RecordManager easier. Assuming the name of the new class is, say, CustomDcRecord, you can tell RecordManager to use it with the following config in recordmanager.ini:

    [Record Classes]
    dc = CustomDcRecord

Note that the class name and file name must match (i.e. CustomDcRecord is defined in CustomDcRecord.php).