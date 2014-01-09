How to set up your environment and get the site up at a high level

    All paths are generic 

####Packages
for centos 6.3 / Redhat

    yum groupinstall "Development tools"
    yum install zlib-devel bzip2-devel openssl-devel ncurses-devel
    yum install python python-devel python-libs python-tools tix tix-devel tkinter yum

####Python
We need python 2.7 or higher (has worked with python 2.6.6)

    which python
    python --version

if below 2.7

    cd ~/workbench

    wget http://python.org/ftp/python/2.7.3/Python-2.7.3.tar.bz2 --no-check-certificate 
    tar xf Python-2.7.3.tar.bz2
    cd Python-2.7.3
    ./configure
    make && make altinstall
    cd ../
    
    wget https://pypi.python.org/packages/source/s/setuptools/setuptools-1.1.4.tar.gz --no-check-certificate
    tar -zxvf setuptools-1.1.4.tar.gz 
    cd setuptools-1.1.4
    /usr/local/bin/python2.7 setup.py install
    cd ../
    
    wget http://pypi.python.org/packages/source/p/pip/pip-1.4.1.tar.gz --no-check-certificate
    tar -zxvf pip-1.4.1.tar.gz
    cd pip-1.4.1
    /usr/local/bin/python2.7 setup.py install
    cd ../

now that we have python 2.7 and pip 2.7 we can install python packages

    /usr/local/bin/pip-2.7 install X (--cert=/usr/ssl/certs/localcerts) if needed
    hyde, beautifulsoup4, html5lib, requests, yum,

import yum
[broke](http://www.centos.org/modules/newbb/print.php?form=1&topic_id=39589&forum=37&order=ASC&start=0)
[help](http://www.plugged.in/linux/using-the-python-api-for-yum.html)