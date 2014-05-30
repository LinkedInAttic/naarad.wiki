1. Check out Naarad code:
<pre>
git clone https://github.com/linkedin/naarad.git
</pre>
1. Make sure you have python, pip and awk.
1. Install the necessary Python libraries using PIP.
<pre>
cd naarad
sudo pip install -r requirements.txt
</pre>
1. (Optional Step) For optional features like static charts (PNG) and overlaid charts, install the optional requirements. Naarad works without these libraries.
<pre>
sudo pip install -r optional_requirements.txt
</pre>

If you have problems in installing the requirements, it is likely due to one of the following issues:

1. [Python version](Troubleshooting#python-version)
1. [Pip version](Troubleshooting#pip-version)
1. [numpy installation issues](Troubleshooting#numpy-installation-issues)
1. [matplotlib installation issues](Troubleshooting#matplotlib-installation-issues)

Please check the [Troubleshooting](Troubleshooting) wiki for more details if you face problems installing naarad.