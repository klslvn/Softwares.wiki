## Prerequisites
          Python  
          pip, virtualenv #for pip installation  

## Windows Installation
Run --> winver #to determine windows version before installation  
### Using Linux Subsystem
1. Control Panel --> Programs --> Turn Windows features on or off --> Enable "Windows Subsystem for Linux (Beta)"
2. Restart the system
3. Open command prompt and type bash
     * Install Ubuntu, create user
     * sudo apt-get -y install python-pip python-virtualenv libyaml-dev libffi-dev libssl-dev
     * Follow "PIP installation"
### Using Cygwin
1. Download [Cygwin](https://cygwin.com/install.html) installer package
2. During installation follow below steps
     * Select 'Install from Internet'
     * Select 'Direct Connection' and select nearby mirror site
     * Select Packages  
            Search "python2" --> Expand "Python" --> Unselect "python2: Python 2 language interpreter"  
            Search "python2-devel" --> Expand "Python" --> Unselect "python2-devel: Python 2 language interpreter"  
            Search "python2-openssl" --> Expand "Python" --> Unselect "python2-openssl: Python OpenSSL bindings"  
            Search "python2-pip" --> Expand "Python" --> Unselect "python2-pip: Python package installation tool"  
            Search "python2-setuptools" --> Expand "Python" --> Unselect "python2-setuptools: Python package management tool"  
            Search "gcc-core" --> Expand "Devel" --> Unselect "gcc-core: GNU Compiler Collection (C, OpenMP)"  
            Search "libffi-devel" --> Expand "Libs" --> Unselect "libffi-devel: Portable foreign function interface library"  
            Search "libtool" --> Expand "Devel" --> Unselect "libtool: Generic library support script"  
            Search "make" --> Expand "Devel" --> Unselect "make: The GNU version of the 'make' utility"  
            Search "openssl" --> Expand "Net" --> Unselect "openssl: A general purpose cryptography toolkit with TLS implementation" and "openssl-devel: A general purpose cryptography toolkit with TLS implementation (development)"  
            Search "curl" --> Expand "Net" --> Unselect "curl: Multi-protocol file transfer tool"  
            Search "git" --> Expand "Devel" --> Unselect "git: Distributed version control system"  
    * Open Cygwin  
            easy_install-2.7 virtualenv  
            Follow "PIP installation"

## Unix / Linux installation
### Ubuntu
apt upgrade  
apt install ansible  

## PIP installation
pip install --upgrade pip #to upgrade pip  
1. virtualenv ENV_NAME
2. source ENV_NAME/bin/activate  
          sudo apt-get install git python-dev #only if git and python-dev are needed  
          pip install ansible #to install ansible through PIP, offers multiple version installation  
          (or)  
          pip install git+https://github.com/ansible/ansible #to install latest version of ansible  

## Post installation checks
ansible all -i localhost, -c local -m ping