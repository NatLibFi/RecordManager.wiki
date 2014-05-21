Compared to harvesting via MetaLib X-Server, The MetaLib KnowledgeBase export harvest has the added benefit of being able to include also MetaLib categories. It requires that a knowledge base export be scheduled to run on the MetaLib server and the results exposed via Apache. 

See the [Configuration](Configuration#metalib-ckb-harvest-specific-settings) page for information on the configuration parameters related to MetaLib harvesting. Note that the sample configuration uses metalib_export.xsl to process the records. This is for normalization but also for dropping privileged information from the records right away.

Here is a sample Apache configuration that could be used on the MetaLib Server (remember to change the MetaLib path if it's not m4_1):

    Alias /recman_export /exlibris/metalib/m4_1/dat01/export
    <Location /recman_export>
        Options Indexes
        Order deny,allow
        Deny from all
        
        Allow from x.y.z    # Restrict access to the IP address of the RecordManager machine

        <IfModule mod_deflate.c>
            # set all output to be compressed
            SetOutputFilter DEFLATE
        </IfModule>
    </Location>

This should typically be put into /exlibris/metalib/m4_1/apache/conf/httpd.conf

You'll also need to schedule MetaLib CKB exports. Here's a short sample script that can be run from crontab:

    #!/bin/csh
    
    setenv inst METALIB
    
    setenv date `date "+%Y%m%d%H%M%S"`
    setenv exp_file {$inst}_export_$date
    setenv tmp_file {$inst}_export_tmp
    
    setenv sw_category Y
    $aleph_proc/p_export dat01,$tmp_file,N,$inst,,,,,ACTIVE,,,,,,
    
    mv $tmp_file $exp_file
    
In the above script, inst is the institution to export.