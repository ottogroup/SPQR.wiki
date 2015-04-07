# Build Instructions
To build and deploy the SPQR components, please execute the build script provided on project root level:

```bash
cd git/spqr
./build.sh
```

The script builds all necessary artifacts (see [pom.xml](https://github.com/ottogroup/SPQR/blob/master/spqr-build/pom.xml) for more information), creates the required folders at 

```bash
/opt/transport/spqr/spqr-node
/opt/transport/spqr/spqr-resman
```
and copies all libraries, start/stop scripts and configuration files to their destination folders. To change the destination folders, please edit the [build.sh](https://github.com/ottogroup/SPQR/blob/master/build.sh) file.