Yamcs Studio is an Eclipse RCP project leveraging the Eclipse Workbench. The build process uses Maven with Tycho. This combination makes it trivial to do headless builds and control our dependencies in a more central manner.


### Requirements
* Eclipse for RCP developers
* JDK 8
* Maven

### Compiling CS-Studio
Yamcs Studio includes many plugins and features that were repackaged from CS-Studio. Before going any further it is essential that you follow their development guidelines first. Refer to their extensive online documentation at http://cs-studio.sourceforge.net/docbook/.

### Compiling Yamcs-Studio
The build is split into two steps due to the use of some POM-first artifacts. To build everything do:

```shell
./buildall.sh
```

This will first build the `yamcs-studio-bundles` reactor (deploying artifacts to the configured target platform), and will then (in a separate maven reactor) build the manifest-first projects under `yamcs-studio-tycho`.
