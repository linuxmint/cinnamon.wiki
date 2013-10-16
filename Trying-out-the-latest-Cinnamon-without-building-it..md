##For Mint and Ubuntu

###From a terminal:

    sudo add-apt-repository ppa:gwendal-lebihan-dev/cinnamon-nightly
    sudo apt-get update
    sudo apt-get install muffin cinnamon

Note for Mint 15: In order to override the installed version, you will also need to add the following lines to ```/etc/apt/preferences```

    Package: *
    Pin: origin ppa.launchpad.net
    Pin-Priority: 700

##For Arch Linux

###From a terminal:

    sudo pacman -S community/muffin community/cinnamon