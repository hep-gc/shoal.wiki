##Building RPMs for Shoal

A script has been written to easily create an RPM for any module of the shoal system.

as root:
```
git clone https://github.com/hep-gc/shoal.git
cd shoal/scripts
./generate_RPMS.sh {command} {shoal_path}
```

{command} can be any of the following:
   * all:    generate all RPMs
   * agent:  generate agent RPM
   * client: generate client RPM
   * server: generate server RPM

{shoal_path} if not included in the arguments defaults to one folder below the active directory
which if following the instructions above should be the root shoal folder.

After generation the RPMs and tar files can be found in their respective dist folder:

* shoal/shoal-agent/dist
* shoal/shoal-server/dist
* shoal/shoal-client/dist
