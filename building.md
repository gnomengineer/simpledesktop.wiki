## Build Process
The building process is fairly easy and quite fast. The output is a Live-CD ISO image (further called live-image).

### Preparation
Out of the box this project provides a suitable collection of applications and configurations.
So continue to [Build](Build) if you want to use the out-of-box configuration.
In case you want to adjust some or all of them this gives you an overview on what is stored in which directory

#### customization-parts
in the directory [customization-parts/skel](customization-parts/skel/) is the content for your end user.
Everything in there ends up in the `HOME` directory of the end user.
It contains mostly static configuration files/folders.

> **Note: Configurations available over a repository are added with the `aftermath.sh` script.**

The [packages.txt](../tree/master/customization-parts/packages.txt) file contains all the applications that are being installed later.

The [customize_airootfs.sh](../tree/master/customization-parts/customize_airootfs.sh) is responsible for customizing the root system later.
It contains important commands for your end system
* complete `useradd` command with the users groups included
* a variable for the `USERNAME`
* setting locale and timezone
* changing root shell
* customize system settings

Then there are hostname, locale.conf and user-rights config files which are added to the systems `/etc` directory.

#### helper scripts
Contains the `aftermath.sh` for installing/downloading configurations on the finished system.
This gets copied to the users `HOME` directory.

It also contains the `install.sh` script which is responsible for partitioning, mounting, copying files and removing live system parts to make a non-live system.
This gets copied to the roots `HOME` directory and is not required on the end system anymore.


#### awesomeWM configuration
In the [src/](../tree/master/src) folder is the complete awesomeWM configuration.
It contains submodules and features according to the [features chapter](features/)

This configuration is later installed via the `aftermath.sh` script and editing locally is not affecting the later installation.

> Note: changing this is not recommended unless you're familiar with AwesomeWM and its configuration

### Build
Once you completed the preparation step or are happy with the given configuration, start the build process  
`./createAndRunCustomISO.sh [OUTPUT_FOLDER]`

This creates a folder called OUTPUT_FOLDER if it does not exist and builds the ISO image according to the configurations above.

The final ISO image is located in `OUTPUT_FOLDER/livecd/out/`
