[ [Home](https://github.com/linkedin/naarad/wiki) || [Supported Metrics](Supported-Metrics) || [Installation](Installation) || [Usage](Usage) || [Examples](Examples) || [Screenshots](Screenshots) || [Troubleshooting](Troubleshooting) ]

### Installation issues
Follow the [Installation](https://github.com/linkedin/naarad/wiki/Installation) instructions to install naarad and its necessary prerequisites. We have found that the steps below should help address most issues encountered during installation of dependencies, specially matplotlib.

* OS dependencies
<pre>
As sudo/root, 
yum install gcc gcc-c++ python-devel freetype-devel libpng-devel libxml2-devel libxslt-devel
</pre>
* Ensure setuptools/distribute are up to date.
<pre>
As sudo/root,
easy_install -U distribute
easy_install -U setuptools
pip install --upgrade distribute
pip install --upgrade setuptools
</pre>
* Python dependencies for Naarad
<pre>
As sudo/root,
pip install --upgrade pyparsing
pip install --upgrade numpy
pip install --upgrade matplotlib
pip install --upgrade lxml
pip install --upgrade pygal
pip install --upgrade argparse
pip install --upgrade pytz
</pre>
* List versions of installed python dependencies for naarad. Versions should match or exceed whats listed below
<pre>
pip list | grep -e numpy -e matplotlib -e pygal -e lxml -e argparse -e lxml -e pyparsing -e pytz
argparse (1.2.1)
pyparsing (2.0.1)
pytz (2013.8)
lxml (3.2.4)
pygal (1.2.0)
numpy (1.7.0)
matplotlib (1.3.1)
</pre>

### Runtime Questions
Q. naarad does not recognize the timestamp in my data files.
A. You can find the list of timestamp formats naarad currently supports @ https://github.com/linkedin/naarad/wiki/Supported-Timestamp-Formats
