Yamcs Studio is an Eclipse RCP project leveraging the Eclipse Workbench. The build process uses Maven with Tycho. This combination makes it trivial to do headless builds and control dependencies in a more central manner.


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

### Running in development mode
Development mode is launched from within an Eclipse instance.

- If you haven't already, install the m2e connectors for buildhelper-maven-plugin and the tycho-configurator by going to `Preferences > Maven > Discover > Open Catalog`
- Import all the maven projects into the workspace by right clicking in the navigator and choosing `Import > Existing Maven Projects`.
- Open `yamcs-studio-repository/yamcs-studio.product`.

![Product Testing](https://github.com/yamcs/yamcs-studio/wiki/images/product-testing.png)

- Click 'Synchronize'.
- Click 'Launch an Eclipse Application'

Unfortunately this will fail the first time, because we need to do some tweaks to the generated launch file. If anybody knows a way around this, please let us know. The reason it fails is because some artifacts exist as multiple versions, and when updating the launch file, the latest version will systematically be included. Some plugins however, require a lower version, which then of course breaks the launch. The way to work around it, is to open the launch configuration (`Run > Run Configurations...`), in the tab Plugins of the yamcs-studio.product configuration, choose a lower version for both javax.servlet and org.antlr.runtime. You'll have to do this workaround every time you perform the synchronize/launch dance.

I would also recommend to tick the option 'Validate plug-ins automatically prior to launching'. This will save you time.

### Generating a final product
Products are not generated from within Eclipse. We rely on Tycho for this. After executing the aforementioned `buildall.sh`, you can find the compressed products under `yamcs-studio-repository/target/products/`. We currently generate 64-bit versions for Mac, Linux and Windows.

### Debugging final products
Launch the product from a console to see the output, or alternatively refer to the log file in the `.metadata/.log` file of your workspace.