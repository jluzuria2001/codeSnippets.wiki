At the time of this writing Ubuntu LTS comes with Python 3.5. 
Python 3.6 comes with a production ready asyncio module, 
new formatted string literals and many more improvements vs the old 3.5 version. 

As a side note, you should be able to use the same procedure on other Debian based systems, 
like Raspbian on Raspberry Pi, just replace _apt_ with _apt-get_ and you are good to go.

First, make sure your system is fully updated:

    sudo apt update
    sudo apt upgrade

Next, install the **default GCC toolchain** with:

    sudo apt install build-essential

Next, we need to install **a few prerequisites** for building Python:

    sudo apt install libssl-dev zlib1g-dev libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev 
    sudo apt install libgdbm-dev libdb5.3-dev libbz2-dev libexpat1-dev liblzma-dev tk-dev

At the time of this writing, the latest stable version of Python is 3.6.1, 
if you want to use a newer version change the next instructions accordingly:

    wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz
    tar xf Python-3.6.1.tar.xz
    cd Python-3.6.1
    ./configure --enable-optimizations
    make -j 8
    sudo make altinstall

Please note the use of _sudo make altinstall_ instead of the typical Linux/Unix _sudo make install_. 
Using _altinstall_ will ensure that you don’t mess with the default system Python.

Once the above is finished, you could invoke the new Python interpreter with:

    python3.6

**python3** will invoke the system Python version, 3.5.

Time to write a **small test program**:

    import sys
 
    name = "I am a Programmer"
    print(f"Hello {name}, from Python version {sys.version}")

If you run the above code on your machine, you would see something like:

    $ python3.6 test.py
    Hello I am a Programmer, from Python version 3.6.1 (default, Jun 30 2017, 11:52:56)
    [GCC 6.3.0 20170516]
    $

