## Building
The building process is fairly easy and quite fast. The output is a Live-CD ISO image (further called live-image).

### Adjust the settings
Change the iso image name in [build.sh](../tree/master/livecd/build.sh) to whatever suits the best. Also adjust the [packages.both](../tree/master/livecd/packages.both) file with the wanted packages

in the [skel](../tree/master/livecd/airootfs/etc/skel) folder are all user configuration located. this becomes the users home directory.  
Adjust the configuration files in here as needed

also change the `hostname` in [hostname](../tree/master/livecd/airootfs/etc/hostname) if needed

Last change the user name in [sudoers:74-76](../tree/master/livecd/airootfs/etc/sudoers) and [customize_airootfs.sh:15-17](../blob/master/livecd/airootfs/root/customize_airootfs.sh) to the desired user name

### Run the build
execute the following command as root in the livecd environment  
`./build.sh`

This produces 2 folders `out/` and `work/`. In `out/` is now the newly created ISO image.
> **Make sure that the whole livecd/ folder has root access only for the build script to work**