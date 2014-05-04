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
<table>
<thead><td>subMetric Name</td><td> Description</td></thead>
<tbody>
<tr><td>alloc</td><td>object allocation in MB (approximate***)</td></tr>
<tr><td>promo</td><td>object promotion in MB (approximate***)</td></tr>
<tr><td>used0</td><td>young gen used memory size (before gc)</td></tr>
<tr><td>used1</td><td>old gen used memory size (before gc)</td></tr>
<tr><td>used</td><td>heap space used memory size (before gc) (excludes perm gen)</td></tr>
<tr><td>commit0</td><td>young gen committed memory size (after gc)</td></tr>
<tr><td>commit1</td><td>old gen committed memory size (after gc)</td></tr>
<tr><td>commit</td><td>heap committed memory size (after gc) (excludes perm gen)</td></tr>
<tr><td>gen0</td><td>young gen collection time, excluding gc_prologue & gc_epilogue</td></tr>
<tr><td>gen0t</td><td>young gen collection time, including gc_prologue & gc_epilogue</td></tr>
<tr><td>gen0usr</td><td>young gen collection time in cpu user secs</td></tr>
<tr><td>gen0sys</td><td>young gen collection time in cpu sys secs</td></tr>
<tr><td>gen0real</td><td>young gen collection time in elapsed time secs</td></tr>
<tr><td>cmsIM</td><td>CMS initial mark pause</td></tr>
<tr><td>cmsRM</td><td>CMS remark pause</td></tr>
<tr><td>cmsRS</td><td>CMS resize pause</td></tr>
<tr><td>GCPause</td><td>all stop-the-world GC pauses</td></tr>
<tr><td>cmsCM</td><td>CMS concurrent mark phase</td></tr>
<tr><td>cmsCP</td><td>CMS concurrent preclean phase</td></tr>
<tr><td>cmsCS</td><td>CMS concurrent sweep phase</td></tr>
<tr><td>cmsCR</td><td>CMS concurrent reset phase</td></tr>
<tr><td>apptime</td><td>amount of time application threads were running</td></tr>
<tr><td>used0AfterGC</td><td>young gen used memory size (after gc)</td></tr>
<tr><td>used1AfterGC</td><td>old gen used memory size (after gc)</td></tr>
<tr><td>usedAfterGC</td><td>heap space used memory size (after gc)</td></tr>
<tr><td>gen1t</td><td>old generation collection/full GC</td></tr>
<tr><td>g1-pause-young</td><td>G1 Young GC Pause (seconds)</td></tr>
<tr><td>g1-pause-mixed</td><td>G1 Mixed GC Pause (seconds)</td></tr>
<tr><td>g1-pause-remark</td><td>G1 Remark Pause (seconds)</td></tr>
<tr><td>g1-pause-cleanup</td><td>G1 Cleanup Pause (seconds)</td></tr>
<tr><td>g1-pause-remark.ref-proc</td><td>G1 Remark: Reference Processing (seconds)</td></tr>
<tr><td>g1-pause-young.parallel</td><td>G1 Young GC Pause: Parallel Operations (ms)</td></tr>
<tr><td>g1-pause-young.parallel.gcworkers</td><td>G1 Young GC Pause: Number of Parallel GC Workers</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-start.avg</td><td>G1 Young GC Pause : Parallel : Avg Time spent in GC worker start (ms)</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-start.max</td><td>G1 Young GC Pause : Parallel : Max Time spent in GC worker start (ms)</td></tr>
<tr><td>g1-pause-young.parallel.ext-root-scanning.avg</td><td>G1 Young GC Pause: Avg Time spent in ext-root-scanning</td></tr>
<tr><td>g1-pause-young.parallel.ext-root-scanning.max</td><td>G1 Young GC Pause: Max Time spent in ext-root-scanning</td></tr>
<tr><td>g1-pause-young.parallel.update-rs.avg</td><td>G1 Young GC Pause: Parallel : Avg Time spent in updating Rsets</td></tr>
<tr><td>g1-pause-young.parallel.update-rs.max</td><td>G1 Young GC Pause: Parallel : Max Time spent in updating Rsets</td></tr>
<tr><td>g1-pause-young.parallel.update-rs.processed-buffers.avg</td><td>G1 Young GC Pause : Parallel : Update Rset : Avg number of processed buffers</td></tr>
<tr><td>g1-pause-young.parallel.update-rs.processed-buffers.max</td><td>G1 Young GC Pause : Parallel : Update Rset : Max number of processed buffers</td></tr>
<tr><td>g1-pause-young.parallel.scan-rs.avg</td><td>G1 Young GC Pause: Parallel : Avg Time spent in scanning Rsets</td></tr>
<tr><td>g1-pause-young.parallel.scan-rs.max</td><td>G1 Young GC Pause: Parallel : Max Time spent in scannning Rsets</td></tr>
<tr><td>g1-pause-young.parallel.object-copy-rs.avg</td><td>G1 Young GC Pause : Parallel : Avg Time spent in Object Copy</td></tr>
<tr><td>g1-pause-young.parallel.object-copy-rs.max</td><td>G1 Young GC Pause : Parallel : Max Time spent in Object Copy</td></tr>
<tr><td>g1-pause-young.parallel.termination.avg</td><td>G1 Young GC Pause : Parallel : Avg Time spent in termination</td></tr>
<tr><td>g1-pause-young.parallel.termination.max</td><td>G1 Young GC Pause : Parallel : Max Time spent in termination</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-other.avg</td><td>G1 Young GC Pause : Parallel : Avg Time spent in other</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-other.max</td><td>G1 Young GC Pause : Parallel : Max Time spent in other</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-total.avg</td><td>G1 Young GC Pause : Parallel : Avg Total time for GC worker</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-total.max</td><td>G1 Young GC Pause : Parallel : Max Total time for GC worker</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-end.avg</td><td>G1 Young GC Pause : Parallel : Avg Time for GC worker end</td></tr>
<tr><td>g1-pause-young.parallel.gc-worker-end.max</td><td>G1 Young GC Pause : Parallel : Max Time for GC worker end</td></tr>
<tr><td>g1-pause-young.code-root-fixup</td><td>G1 Young GC Pause : Time spent in code root fixup (ms)</td></tr>
<tr><td>g1-pause-young.clear-ct</td><td>G1 Young GC Pause: Time spent in clear ct (ms)</td></tr>
<tr><td>g1-pause-young.other</td><td>G1 Young GC Pause: Time spent in other (ms)</td></tr>
<tr><td>g1-pause-young.other.choose-cset</td><td>G1 Young GC Pause : Other : Time spent in choosing CSet (ms)</td></tr>
<tr><td>g1-pause-young.other.ref-proc</td><td>G1 Young GC Pause : Other : Time spent in reference processing (ms)</td></tr>
<tr><td>g1-pause-young.other.reg-enq</td><td>G1 Young GC Pause : Other : Time spent in reg-enq(ms)</td></tr>
<tr><td>g1-pause-young.other.free-cset</td><td>G1 Young GC Pause : Other : Time spent in processing free Cset(ms)</td></tr>
<tr><td>g1-pause-mixed.parallel</td><td>G1 Mixed GC Pause: Parallel Operations (ms)</td></tr>
<tr><td>g1-pause-mixed.parallel.gcworkers</td><td>G1 Mixed GC Pause: Number of Parallel GC Workers</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-start.avg</td><td>G1 Mixed GC Pause : Parallel : Avg Time spent in GC worker start (ms)</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-start.max</td><td>G1 Mixed GC Pause : Parallel : Max Time spent in GC worker start (ms)</td></tr>
<tr><td>g1-pause-mixed.parallel.ext-root-scanning.avg</td><td>G1 Mixed GC Pause: Avg Time spent in ext-root-scanning</td></tr>
<tr><td>g1-pause-mixed.parallel.ext-root-scanning.max</td><td>G1 Mixed GC Pause: Max Time spent in ext-root-scanning</td></tr>
<tr><td>g1-pause-mixed.parallel.update-rs.avg</td><td>G1 Mixed GC Pause: Parallel : Avg Time spent in updating Rsets</td></tr>
<tr><td>g1-pause-mixed.parallel.update-rs.max</td><td>G1 Mixed GC Pause: Parallel : Max Time spent in updating Rsets</td></tr>
<tr><td>g1-pause-mixed.parallel.update-rs.processed-buffers.avg</td><td>G1 Mixed GC Pause : Parallel : Update Rset : Avg number of processed buffers</td></tr>
<tr><td>g1-pause-mixed.parallel.update-rs.processed-buffers.max</td><td>G1 Mixed GC Pause : Parallel : Update Rset : Max number of processed buffers</td></tr>
<tr><td>g1-pause-mixed.parallel.scan-rs.avg</td><td>G1 Mixed GC Pause: Parallel : Avg Time spent in scanning Rsets</td></tr>
<tr><td>g1-pause-mixed.parallel.scan-rs.max</td><td>G1 Mixed GC Pause: Parallel : Max Time spent in scannning Rsets</td></tr>
<tr><td>g1-pause-mixed.parallel.object-copy-rs.avg</td><td>G1 Mixed GC Pause : Parallel : Avg Time spent in Object Copy</td></tr>
<tr><td>g1-pause-mixed.parallel.object-copy-rs.max</td><td>G1 Mixed GC Pause : Parallel : Max Time spent in Object Copy</td></tr>
<tr><td>g1-pause-mixed.parallel.termination.avg</td><td>G1 Mixed GC Pause : Parallel : Avg Time spent in termination</td></tr>
<tr><td>g1-pause-mixed.parallel.termination.max</td><td>G1 Mixed GC Pause : Parallel : Max Time spent in termination</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-other.avg</td><td>G1 Mixed GC Pause : Parallel : Avg Time spent in other</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-other.max</td><td>G1 Mixed GC Pause : Parallel : Max Time spent in other</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-total.avg</td><td>G1 Mixed GC Pause : Parallel : Avg Total time for GC worker</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-total.max</td><td>G1 Mixed GC Pause : Parallel : Max Total time for GC worker</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-end.avg</td><td>G1 Mixed GC Pause : Parallel : Avg Time for GC worker end</td></tr>
<tr><td>g1-pause-mixed.parallel.gc-worker-end.max</td><td>G1 Mixed GC Pause : Parallel : Max Time for GC worker end</td></tr>
<tr><td>g1-pause-mixed.code-root-fixup</td><td>G1 Mixed GC Pause : Time spent in code root fixup (ms)</td></tr>
<tr><td>g1-pause-mixed.clear-ct</td><td>G1 Mixed GC Pause: Time spent in clear ct (ms)</td></tr>
<tr><td>g1-pause-mixed.other</td><td>G1 Mixed GC Pause: Time spent in other (ms)</td></tr>
<tr><td>g1-pause-mixed.other.choose-cset</td><td>G1 Mixed GC Pause : Other : Time spent in choosing CSet (ms)</td></tr>
<tr><td>g1-pause-mixed.other.ref-proc</td><td>G1 Mixed GC Pause : Other : Time spent in reference processing (ms)</td></tr>
<tr><td>g1-pause-mixed.other.reg-enq</td><td>G1 Mixed GC Pause : Other : Time spent in reg-enq(ms)</td></tr>
<tr><td>g1-pause-mixed.other.free-cset</td><td>G1 Mixed GC Pause : Other : Time spent in processing free Cset(ms)</td></tr>
<tr><td>g1-eden-occupancy-before-gc</td><td>G1 Eden Occupancy (MB) (Before GC)</td></tr>
<tr><td>g1-eden-capacity-before-gc</td><td>G1 Eden Capacity (MB) (Before GC)</td></tr>
<tr><td>g1-eden-occupancy-after-gc</td><td>G1 Eden Occupancy (MB) (After GC)</td></tr>
<tr><td>g1-eden-capacity-after-gc</td><td>G1 Efen Capacity (MB) (After GC)</td></tr>
<tr><td>g1-survivor-before-gc</td><td>G1 Survivor Size (MB) (Before GC)</td></tr>
<tr><td>g1-survivor-after-gc</td><td>G1 Survivor Size (MB) (After GC)</td></tr>
<tr><td>g1-heap-occupancy-before-gc</td><td>G1 Heap Occupancy (MB) (Before GC)</td></tr>
<tr><td>g1-heap-capacity-before-gc</td><td>G1 Heap Capacity (MB) (Before GC)</td></tr>
<tr><td>g1-heap-occupancy-after-gc</td><td>G1 Heap Occupancy (MB) (After GC)</td></tr>
<tr><td>g1-heap-capacity-after-gc</td><td>G1 Heap Capacity (MB) (After GC)</td></tr>
<tr><td>g1-young-cpu.sys</td><td>G1 Young GC : sys cpu time (seconds)</td></tr>
<tr><td>g1-young-cpu.usr</td><td>G1 Young GC : usr cpu time (seconds)</td></tr>
<tr><td>g1-young-cpu.real</td><td>G1 Young GC : elapsed time (seconds)</td></tr>
<tr><td>g1-mixed-cpu.usr</td><td>G1 Mixed GC : usr cpu time (seconds)</td></tr>
<tr><td>g1-mixed-cpu.sys</td><td>G1 Mixed GC : sys cpu time (seconds)</td></tr>
<tr><td>g1-mixed-cpu.real</td><td>G1 Mixed GC : elapsed time (seconds)</td></tr>
</tody>
</table>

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
