## Installation

The _simpledesktop_ environment can be installed by building the ISO image from the code, download and use the pre-built ISO image or install only the awesome configuration from source.

### From (pre-built) ISO
download the image file from [here](.) or build your own image following the [build steps](building)
continue with installing the live environment onto the disk.

Once the live-image is booted run
`./aftermath.sh` to install and configure zsh, awesome, vim and the system.  
Now run `./installToDisk.sh` to remove live-image parts and make it a stable OS.

### Awesome Configuration
to only use the awesome configuration clone this repo  
`git clone --recursive https://github.com/gnomengineer/simpledesktop.git /tmp/simpledesktop`  
and copy the content from src folder to your local awesome directory. **the directory has to exist**  
`cp -r /tmp/simpledesktop/src/* ~/.config/awesome/`