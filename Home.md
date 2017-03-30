# queryperfpp 

## Installation on Fedora release 25

Tested 2017-03-23 by Linus

Make sure you have Bundy installed! (https://github.com/bundy-dns/bundy/wiki/Installation-on-Fedora-Linux)
 
We are now ready to get and compile queryperfpp:

    # git clone https://github.com/cstrotm/queryperfpp.git

    # cd queryperfpp

    # export BOOST_HEADER_DIR=/usr/include/boost
    # export BUNDY_SRC_DIR=/path/to/bundy/source/dir
    # export BUNDY_INSTALL_DIR=/opt/bundy

    # ./configure --with-boost-include=${BOOST_HEADER_DIR} \
    --with-bundy-include=${BUNDY_SRC_DIR}/src/lib \
    --with-bundy-lib=${BUNDY_INSTALL_DIR}/lib \
    --with-asio-include=${BUNDY_SRC_DIR}/ext/asio

    # make
    # sudo make install

At the end of these steps, queryperfpp should be installed in /usr/local/bin/queryperf++.
