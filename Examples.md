[ [Home](https://github.com/linkedin/naarad/wiki) || [Supported Metrics](Supported-Metrics) || [Installation](Installation) || [Usage](Usage) || [Examples](Examples) || [Screenshots](Screenshots) || [Troubleshooting](Troubleshooting) ]

Some logs and config files are included in the source code. You can run these commands to try naarad out.
GC example:
<pre>
bin/naarad -i examples/logs/ -o ~/tmp/naarad examples/conf/config-gc
</pre>
This generates a results in ~/tmp/naarad. Fire up a browser to view ~/tmp/naarad/Report.html to see all the plots in one place.

SAR example:
<pre>
bin/naarad -i test/data/logs/ -o ~/tmp/naarad test/conf/config-sar 
</pre>
View Results.html in firefox (Chrome complains about cross-domain issues). Note that the sar config specifies plotting graphs using dygraphs.

[Screenshots](Screenshots)