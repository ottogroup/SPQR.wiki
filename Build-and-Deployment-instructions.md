# Build Instructions
To build and deploy the SPQR components, please execute the build script provided on project root level:

```bash
cd git/spqr
./build.sh /home/mnxfst/git/spqr/ /opt/transport/streaming/spqr/
```
(attention: **all folders must be as absolute paths**)

The script asks for the SPQR source folder as well as the selected destination folder. It builds all necessary artifacts and deploys the required nodes into the destination folder. 

For more detailed/technical information, please check the [build.sh](https://github.com/ottogroup/SPQR/blob/master/build.sh) file.