##This information is Outdated!

For information on building shoal rpms please see the following:

https://github.com/hep-gc/shoal/wiki/Building-Shoal-RPMs

## Building the client RPMs

The client RPMs are built entirely by the python setup tools.

as root:
```
git clone https://github.com/hep-gc/shoal.git
cd shoal/shoal-client/
python setup.py bdist_rpm
cd dist
ls
# rpms are here
```
    
## Building the agent RPMs

Building the agent RPMs is a two step process. First you make the tarball and move it into place and then use the rpmbuild tool to make it.

as root:
```
git clone https://github.com/hep-gc/shoal.git
cd shoal/shoal-agent/
python setup.py bdist_rpm
mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
cd dist
cp shoal-agent-0.7.1.tar.gz ~/rpmbuild/SOURCES/.
rpmbuild -ba shoal-agent.spec
cd ~/rpmbuild/RPMS/noarch
# rpms are here
```

check to make sure there is a configuration file contained in the RPM, and the requirements are resonable:

```
rpm -qpl shoal-agent-0.7.1-1.noarch.rpm
rpm -qpR shoal-agent-0.7.1-1.noarch.rpm
```


## Building Server RPMs

as root:
```
git clone https://github.com/hep-gc/shoal.git
cd shoal/shoal-server/
python setup.py bdist_rpm --requires="pygeoip >= 0.2.5,pika >= 0.9.11,web.py >= 0.3"
cd dist
ls
# rpms are here
```


**Note:** that we should be able to build this from the tarball created with bdist. Details on this Issue:#48.

**Note:** That is you have already installed shoal when you build the RPM the configuration files will not be included. To fix this, remove the configuration files before hand. This can be changed by removing the if statements relating to configuration files in the setup.py