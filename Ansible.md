Run --> winver #to determine windows version  
## Windows Installation
### Using Linux Subsystem
1. Control Panel --> Programs --> Turn Windows features on or off --> Enable "Windows Subsystem for Linux (Beta)"  
2. Restart  
3. Open command prompt and type bash  
     * Install Ubuntu, create user  
     * sudo apt-get -y install python-pip python-virtualenv libyaml-dev libffi-dev libssl-dev  
     * virtualenv ENV_NAME  
     * source ENV_NAME/bin/activate  
            sudo apt-get install git python-dev  
            pip install --upgrade pip  
            pip install git+https://github.com/ansible/ansible  
            ansible all -i localhost, -c local -m ping  
### Using Cygwin
1. Download [Cygwin](https://cygwin.com/install.html) installer package  
2. During installation follow below steps  
     * Select 'Install from Internet'  
     * Select 'Direct Connection' and select nearby mirror site  
     * Select Packages  
            Search "python2" --> Expand "Python" --> Unselect row containing "python2: Python 2 language interpreter"  
            Search "python2-devel" --> Expand "Python" --> Unselect row containing "python2-devel: Python 2 language interpreter"  
            Search "python2-openssl" --> Expand "Python" --> Unselect row containing "python2-openssl: Python OpenSSL bindings"  
            Search "python2-pip" --> Expand "Python" --> Unselect row containing "python2-pip: Python package installation tool"  
            Search "python2-setuptools" --> Expand "Python" --> Unselect row containing "python2-setuptools: Python package management tool"  
            Search "gcc-core" --> Expand "Devel" --> Unselect row containing "gcc-core: GNU Compiler Collection (C, OpenMP)"  
            Search "libffi-devel" --> Expand "Libs" --> Unselect row containing "libffi-devel: Portable foreign function interface library"  
            Search "libtool" --> Expand "Devel" --> Unselect row containing "libtool: Generic library support script"  
            Search "make" --> Expand "Devel" --> Unselect row containing "make: The GNU version of the 'make' utility"  
            Search "openssl" --> Expand "Net" --> Unselect rows containing "openssl: A general purpose cryptography toolkit with TLS implementation" and "openssl-devel: A general purpose cryptography toolkit with TLS implementation (development)"  
            Search "curl" --> Expand "Net" --> Unselect row containing "curl: Multi-protocol file transfer tool"  
            Search "git" --> Expand "Devel" --> Unselect row containing "git: Distributed version control system"  
    * Open Cygwin  
            easy_install-2.7 virtualenv  
            virtualenv ENV_NAME  
            source ENV_NAME/bin/activate
              pip install git+https://github.com/ansible/ansible
