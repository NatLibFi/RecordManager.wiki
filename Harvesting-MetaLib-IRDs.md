RecordManager can harvest IRD records (database descriptions) from MetaLib using MetaLib's X-Server. IRDs are stored in an extended MARC format which can be processed as MARC. Since X-Server does not support deletions, harvesting is done by retrieving all records matching a query and comparing the results with the records already existing in RecordManager's database. Any records that no longer exist in the harvested set are marked deleted, modified records are updated and new records are added. The number of active IRDs is typically low enough that this will only takes seconds to complete. 

**N.B.** The records need to be modified because they contain privileged information. There is a sample transformation for normalization of the records (metalib_ird.xsl). This transformation strips most non-standard fields from the records including the ones that contain authorization information.

See the [Configuration page](Configuration) for information on the settings. 
