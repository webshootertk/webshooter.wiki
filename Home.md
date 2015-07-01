##Webshooter wiki

##Python
###Installing / Upgrading Python
* [current support versions](http://www.python.org/getit/)

First try using your package manager, else install from source

### [Python 2.7.8](http://www.python.org/getit/releases/2.7.8/)
 cd ~/workbench

    wget --no-check-certificate https://www.python.org/ftp/python/2.7.8/Python-2.7.8.tar.xz
    tar xf Python-2.7.8.tar.zx 
    cd Python-2.7.8
    ./configure --prefix=/Users/username/workbench/Python2.7.8
    make && make install    
    cd ../
    
    wget https://pypi.python.org/packages/source/s/setuptools/setuptools-1.1.4.tar.gz --no-check-certificate
    tar -zxvf setuptools-1.1.4.tar.gz 
    cd setuptools-1.1.4
    /Users/username/workbench/python2.7.8 setup.py install --user
    cd ../
    
    wget http://pypi.python.org/packages/source/p/pip/pip-1.4.1.tar.gz --no-check-certificate
    tar -zxvf pip-1.4.1.tar.gz
    cd pip-1.4.1
    /Users/username/workbench/python2.7.8 setup.py install --user
    cd ../

now that we have python 2.7 and pip 2.7 we can install python packages

    /usr/local/bin/pip-2.7 install X (--cert=/usr/ssl/certs/localcerts) if needed

### [Python 3.3.3](http://www.python.org/getit/releases/3.3.3/)
 cd ~/workbench

    wget http://www.python.org/ftp/python/3.3.3/Python-3.3.3.tgz --no-check-certificate 
    tar xf Python-3.3.3.tgz 
    cd Python-3.3.3
    ./configure --prefix=/Users/username/workbench/Python3.3.3
    make && make install
    cd ../
    
    wget https://pypi.python.org/packages/source/s/setuptools/setuptools-5.3.tar.gz#md5=f4e0aa872b3e64de38c5acb478c9452b --no-check-certificate
    tar -zxvf setuptools-5.3.tar.gz 
    cd setuptools-5.3
    /Users/username/workbench/python3.3.3 setup.py install --user
    cd ../
    
    wget https://pypi.python.org/packages/source/p/pip/pip-1.5.6.tar.gz#md5=01026f87978932060cc86c1dc527903e --no-check-certificate
    tar -zxvf pip-1.5.6.tar.gz
    cd pip-1.5.6
    /Users/username/workbench/python3.3.3 setup.py install --user
    cd ../

now that we have python 3.3 and pip 3.3 we can install python packages

    /usr/local/bin/pip-3.3 install X (--cert=/usr/ssl/certs/localcerts) if needed

### Virtual ENV
* [Chris Scott](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/)

        virtualenv -p /path/to/bin/python2.7 env