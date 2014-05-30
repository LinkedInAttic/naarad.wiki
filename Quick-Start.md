This is a "Getting Started" guide for using naarad to analyze performance of a single machine.

1. Start performance data collection

    Naarad comes with sar.sh script that will let you collect logs on the machine. It takes log directory as an argument.

    <pre>
    bin/sar.sh log_dir
    </pre>

2. Run tests

    Run your performance test. Or wait for something interesting to happen if its a live server :)

3. Stop performance data collection

    If you want to, kill sar.sh

4. Run naarad

    Run naarad with input directory from step 1 and give it an output directory where you want naarad report to be saved.

    <pre>
    bin/naarad -i log_dir -o naarad_output
    </pre>

5. View naarad report

    Open summary.html or report.html in naarad's output directory (from step 4 above) to investigate the performance issue.

For more details and config options see [Usage](wiki/Usage) section.