# Shoal Server

Create a testing directory:

    mkdir ~/testing
    cd ~
    virtualenv testing
    cd testing
    git clone git://github.com/hep-gc/shoal.git

Make a user version of the config file:

    mkdir ~/.shoal/
    cp shoal/shoal-server/shoal_server.conf ~/.shoal/.

Edit shoal_server.conf to point to your checkout of the shoal-server:

    vim ~/.shoal/shoal_server.conf
    shoal_dir = ~/testing/shoal/shoal-server