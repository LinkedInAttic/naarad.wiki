[ [Home](https://github.com/linkedin/naarad/wiki) || [Supported Metrics](Supported-Metrics) || [Installation](Installation) || [Usage](Usage) || [Examples](Examples) || [Screenshots](Screenshots) || [Troubleshooting](Troubleshooting) ]

The following metric types are supported currently:
* GC logs
* Generic metrics in CSV format
* All singly printed SAR logs
* INNOTOP logs
* Jmeter JTL/XML Files
* /proc/vmstat
* /proc/meminfo
* /proc/zoneinfo

### Section naming convention
Metric type is currently inferred from the name of the section. So the section name should follow this convention:

* Section name should begin with the metric name. Currently supported metric names are: GC, SAR-cpuusage, SAR-device, SAR-cpuhz, SAR-memory, SAR-memutil, SAR-paging, SAR-etcp, SAR-tcp, SAR-dev, SAR-edev, SAR-sock and JMETER.
* Rest of the section name should be separate from metric name by a dash (-)

E.g., GC-1, GC-a-1, SAR-cpuusge-host1 etc are valid section names, while GC_1, GC 1, SAR-cpuusage:host1 are not valid.

### Generic metric in CSV format

You can also define your own metric, say e.g., MYAPP-PERF and write a section with that as long as the infile option points to a csv file. But you need to define the separator character (usually comma) using the option sep. You also need to define all the columns in the csv file with option columns. First column is always assumed to be timestamp, so columns option should specify all options from 2nd column onwards. An example of MYAPP-PERF section could be:
<pre>
[MYAPP-PERF]
infile=/app/logs/myapplog.csv
columns=throughput latency
sep=,

[GRAPH]
graphs=MYAPP-PERF.throughput,MYAPP-PERF.latency
outdir=/home/ritesh/naarad-out
</pre>

### Garbage Collection (GC)

GC logs are supported using an awk parsing engine called PrintGCStats. Supported GC logs should have DateStamps (JVM option -XX:+PrintGCDateStamps).

The following sub-metrics can be specified for GC:

* gen0(s) - young gen collection time, excluding gc_prologue & gc_epilogue.
* gen0t(s) - young gen collection time, including gc_prologue & gc_epilogue
* gen0usr(s) - young gen collection time in cpu user secs
* gen0sys(s) - young gen collection time in cpu sys secs
* gen1i(s) - train generation incremental collection
* gen1t(s) - old generation collection/full GC
* cmsIM(s) - CMS initial mark pause
* cmsRM(s) - CMS remark pause
* cmsRS(s) - CMS resize pause
* GC(s) - all stop-the-world GC pauses
* cmsCM(s) - CMS concurrent mark phase
* cmsCP(s) - CMS concurrent preclean phase
* cmsCS(s) - CMS concurrent sweep phase
* cmsCR(s) - CMS concurrent reset phase
* alloc(MB) - object allocation in MB (approximate***)
* promo(MB) - object promotion in MB (approximate***)
* used0(MB) - young gen used memory size (before gc)
* used1(MB) - old gen used memory size (before gc)
* used(MB) - heap space used memory size (before gc) (excludes perm gen)
* commit0(MB) - young gen committed memory size (after gc)
* commit1(MB) - old gen committed memory size (after gc)
* commit(MB) - heap committed memory size (after gc) (excludes perm gen)
* apptime(s) - amount of time application threads were running
* appstop(s) - amount of time application threads were stalled
* safept(s) - amount of time the VM spent at safepoints (app threads stopped)

So, e.g., you can specify all GC options using this section:
<pre>
[GC]
infile=/home/ritesh/logs/gc.log
gc-options=GC alloc promo used0 used1 used commit0 commit1 commit gen0 gen0t gen0usr gen0sys cmsIM cmsRM cmsRS cmsCM cmsCS csmCR apptime safept gen1t gen1i
</pre>

### System metrics using sar

Naarad supports various sar metrics, each one as its own metric. Supported metrics and the corresponding command needed to collect them are listed here (note that last argument controls how frequently metrics are printed in the log and can be updated as suitable):

* SAR-cpuusage using command: sar -u ALL 1
* SAR-device using command: sar -d 1
* SAR-memory using command: sar -R 1
* SAR-memutil using command: sar -r 1
* SAR-paging using command: sar -B 1
* SAR-swapping using command: sar -W 1
* SAR-dev using command: sar -n DEV 1
* SAR-edev using command: sar -n EDEV 1
* SAR-tcp using command: sar -n TCP 1
* SAR-etcp using command: sar -n ETCP 1
* SAR-sock using command: sar -n SOCK 1
