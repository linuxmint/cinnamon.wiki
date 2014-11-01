## Debian-based systems
### Add APT sources repositories

####Open /etc/apt/sources.list
For each deb line, add the same line with deb replaced with deb-src.
For instance, here's how it should look in Linux Mint 13:

    deb http://packages.linuxmint.com maya main upstream import
    deb-src http://packages.linuxmint.com maya main upstream import

    deb http://archive.ubuntu.com/ubuntu/ precise main restricted universe multiverse
    deb-src http://archive.ubuntu.com/ubuntu/ precise main restricted universe multiverse

    deb http://archive.ubuntu.com/ubuntu/ precise-updates main restricted universe multiverse
    deb-src http://archive.ubuntu.com/ubuntu/ precise-updates main restricted universe multiverse

    deb http://extras.ubuntu.com/ubuntu precise main
    deb-src http://extras.ubuntu.com/ubuntu precise main


____________________________________
### Install all the packages needed to compile muffin and cinnamon

####In a terminal:

    apt-get update
    apt-get install dpkg-dev
    apt-get build-dep muffin
    apt-get build-dep cinnamon

____________________________________
### Get the latest git code for muffin and cinnamon

####In a terminal:

    git clone git://github.com/linuxmint/muffin.git
    git clone git://github.com/linuxmint/Cinnamon.git

____________________________________
### Compile and install the new Muffin

####In a terminal:

    cd muffin
    dpkg-buildpackage
    cd ..   # the .deb files are in the parent directory

Then make sure to install the packages you just built, in particular:

    libmuffin-dev
    gir1.2-muffin-3.0
    libmuffin0
    muffin (not needed to compile cinnamon, but you may as well if muffin is already installed on your system)
    muffin-common

To install these, you can use "dpkg -i" in the terminal. Assuming there are no other debs in the directory, you could type "sudo dpkg -i *.deb".

_____________________________________
### Compile and install the new Cinnamon

#### In a terminal:

    cd Cinnamon
    ./autogen.sh
    dpkg-buildpackage

This produces a cinnamon deb file in the parent directory, which you can install with gdebi or dpkg -i.


### Optional: Compiling from the stable branch

The instructions above compile muffin and Cinnamon from their "master" branch, which isn't always stable. To compile from the stable branch, you need to to the following (for both muffin and Cinnamon):
    
    cd muffin
    git checkout -b stable origin/stable
    dpkg-buildpackage

And for cinnamon:

    cd Cinnamon
    git checkout -b stable origin/stable
    ./autogen.sh
    dpkg-buildpackage
