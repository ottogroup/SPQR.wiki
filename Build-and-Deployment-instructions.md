# Build Instructions
To ease the build process, the framework provides a [build project](https://github.com/ottogroup/SPQR/tree/master/spqr-build) which helps to build all required artifacts by executing maven only once. To execute the script, please change into the _spqr-build_ directory:

```bash
cd ~/git/spqr-build
```

...and execute the maven build by running:
```bash
mvn clean; mvn install
```

The result should somehow like this:

```bash
[INFO] ------------------------------------------------------------------------
[INFO] Building spqr-build 0.2.0
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-install-plugin:2.3:install (default-install) @ spqr-build ---
[INFO] Installing /home/mnxfst/git/spqr/spqr-build/pom.xml to /home/mnxfst/.m2/repository/com/ottogroup/bi/spqr/spqr-build/0.2.0/spqr-build-0.2.0.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO] 
[INFO] spqr-parent ....................................... SUCCESS [0.748s]
[INFO] spqr-base ......................................... SUCCESS [1.775s]
[INFO] spqr-repositpry ................................... SUCCESS [0.884s]
[INFO] spqr-micro-pipeline ............................... SUCCESS [4.175s]
[INFO] spqr-node ......................................... SUCCESS [6.551s]
[INFO] spqr-kafka ........................................ SUCCESS [1.886s]
[INFO] spqr-twitter ...................................... SUCCESS [2.334s]
[INFO] spqr-webtrends .................................... SUCCESS [1.145s]
[INFO] spqr-json ......................................... SUCCESS [0.811s]
[INFO] spqr-build ........................................ SUCCESS [0.107s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 20.576s
[INFO] Finished at: Tue Apr 07 14:18:32 CEST 2015
[INFO] Final Memory: 57M/438M
[INFO] ------------------------------------------------------------------------
mnxfst@mnxfst-desktop:~/git/spqr/spqr-build$ 
```

Now, everything is ready for deployment.

# Deployment Instructions
Next step is to deploy SPQR into its distribution folder located at: (please choose one that fits into your system layout)

```bash
mnxfst@mnxfst-desktop:/opt/transport/streaming/spqr
```

The folder shows these sub-folders:
```bash
mnxfst@mnxfst-desktop:/opt/transport/streaming/spqr$ ls -laptr
total 16
drwxrwxr-x 2 mnxfst mnxfst 4096 Apr  7 14:25 spqr-node/
drwxrwxr-x 2 mnxfst mnxfst 4096 Apr  7 14:26 spqr-resman/
```



