Yamcs Studio is an Eclipse RCP project leveraging the Eclipse Workbench. The build process uses Maven with Tycho. This combination makes it trivial to do headless builds and control dependencies in a more central manner.

Since Yamcs-Studio includes many features and plugins from CS-Studio, these projects are managed using git submodules. We could have also set up some central repository with all the CS-Studio binaries, but it's a lot more useful if you have the source code on your developer machine so that you can easily navigate the code, and make changes to it within Eclipse.


### Prerequisites
* Eclipse for RCP developers (Luna recommended)
* JDK 8
* Maven

### Developer Setup
* Clone the repository
```
    git clone https://github.com/yamcs/yamcs-studio.git
    cd yamcs-studio
```
* Update the `.git/config` with the CS-Studio submodules information.
```
    git submodule init
```
* Clone all git submodules as well. They are 'separate' nested git repositories. Read up on this, if this is new to you.
```
    git submodule update
```
* Run the `make-platform.sh` helper script. This will guide you through the whole process of setting up the CS-Studio dependencies.
```
    ./make-platform.sh
```
* With that out of the way, we're now ready to generate the actual Yamcs-Studio product. We use maven for that, but since we need to use two different reactors, we have a simple wrapper script that builds both:
```
    ./make-product.sh
```
* The final Products can be found in `yamcs-studio-repository/target/products/`. We currently generate 64-bit versions for Mac, Linux and Windows.

### Keeping it up-to-date
In general we try to stick to a stable version of our upstream CS-Studio dependencies so that you don't need to go through that lengthy process every time. Assuming that none of the submodules were updated, you typically only run `make-product.sh` to generate the Yamcs-Studio product.

If, however, `git status` starts outputting weird error messages, it may be time for you to update your entire CS-Studio Platform. You'll want to do something like this:
```
git submodule update
./make-platform.sh
./make-product.sh
```
This will give you the option to update your platform in-place, or to replace it entirely. Be aware that `git submodule update` will really update your submodules, thereby losing any local uncommited changes you may have made in there. This is because submodules by default are set to a detached HEAD. If you want to keep your changes when updating submodules, set them aside using `git stash`, or commit them on a branch which you can `git checkout` again after having updated your submodules.

### Debugging final products
Launch the product from a console to see the output, or alternatively refer to the log file in the `.metadata/.log` file of your workspace.


### Next up, Eclipse

*TODO this section is not yet up-to-date. Refer to the documentation of CS-Studio for extra tweaks needed in your Eclipse preferences*

With the previous steps all successfully completed, we now continue with getting it working from within Eclipse. This requires a bit more manual set-up, but the end result is worth it, since you will not have to sit through a 15-minute `mvn clean verify` on every change.

- If you haven't already, install the m2e connectors for buildhelper-maven-plugin and the tycho-configurator by going to `Preferences > Maven > Discover > Open Catalog`
- Import all the maven projects into the workspace by right clicking in the navigator and choosing `Import > Existing Maven Projects`.
- Open `yamcs-studio-repository/yamcs-studio.product`.

![Product Testing](https://github.com/yamcs/yamcs-studio/wiki/images/product-testing.png)

- Click 'Synchronize'.
- Click 'Launch an Eclipse Application'

Unfortunately this will fail the first time, because we need to do some tweaks to the generated launch file. If anybody knows a way around this, please let us know. The reason it fails, is because some artifacts exist as multiple versions, and when updating the launch file, the latest version will systematically be included. Some plugins however, require a lower version, which then of course breaks the launch. The way to work around it, is to open the launch configuration (`Run > Run Configurations...`), in the tab Plugins of the yamcs-studio.product configuration, choose a lower version for both javax.servlet and org.antlr.runtime. You'll have to do this workaround every time you perform the synchronize/launch dance.

I would also recommend to tick the option 'Validate plug-ins automatically prior to launching'. This will save you time.
