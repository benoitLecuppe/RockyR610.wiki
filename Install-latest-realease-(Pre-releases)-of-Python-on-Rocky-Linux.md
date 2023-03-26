Unlike on windows, you must compil the pre-realese of python for rocky linux
1. cd /usr/src 
2. wget https://www.python.org/ftp/python/3.12.0/Python-3.12.0a6.tgz
> download python files
3. tar xzf Python-3.11.1.tgz
> unpack source files
4. cd Python[Tab]
> change to directory tha strat with Pyton
5. ./configure --enable-optimizations
> create the makefile to build python
6. make -j 4
> execute the makefile with 4 parallel jobs
7. make altinstall
> install the new python verison
8 python3.12
> test if python is OK
9. sudo ln -sf /usr/bin/python3.12 /usr/bin/python  
sudo ln -sf /usr/bin/python3.12 /usr/bin/python3
> modify symbolink ling to run the last version by default
