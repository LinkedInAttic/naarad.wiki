### Installation issues
Follow the [Installation](https://github.com/linkedin/naarad/wiki/Installation) instructions on to install naarad and its necessary prerequisites. We have found that the steps below should help address most issues encountered during installation of dependencies, specially matplotlib.

* OS dependencies
<pre>
sudo yum install gcc gcc-c++ python-devel freetype-devel libpng-devel libxml2-devel libxslt-devel
</pre>
* Ensure setuptools/distribute are up to date.
<pre>
As sudo/root,
easy_install -U distribute
easy_install -U setuptools
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade distribute
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade setuptools
</pre>
* Python dependencies for Naarad
<pre>
As sudo/root,
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade pyparsing
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade numpy
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade matplotlib
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade lxml
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade pygal
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade argparse
pip install --proxy PROXY_HOST:PROXY_PORT --upgrade pytz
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