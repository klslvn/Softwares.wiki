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
            "python2", "python2-devel", "python2-openssl", "python2-pip", "python2-setuptools" under "Python"  
            "gcc-core", "libtool", "make", "git" under "Devel"  
            "libffi-devel" under "Libs"  
            "openssl", "openssl-devel", "curl" under "Net"  
3. Open Cygwin  
    *  easy_install-2.7 virtualenv  
    *  Follow "PIP installation"

## Unix / Linux installation
### Ubuntu
apt upgrade  
apt install ansible 
### Ubuntu with personal package archive
apt install software-properties-common  
apt-add-repository ppa:ansible/ansible  
### Ubuntu with pip
apt-get update  
apt-get install python-minimal virtualenv python-dev build-essential  
Follow "PIP installation"  
### RedHat / CentOS - Not working as asciidoc couldn't be installed
yum update  
yum install **_asciidoc_** python-jinja2 PyYAML git python-setuptools rpm-build python2-devel  python-paramiko python-six python2-cryptography sshpass  
git clone git://github.com/ansible/ansible.git  
make rpm  
rpm -Uvh RPM_FILE  
### RHEL with EPEL - Not working as epel-release couldn't be installed
yum install _**epel-release**_  
yum install ansible  
### RHEL with pip
yum groupinstall 'Development Tools'  
yum install python-virtualenv libffi-devel openssl-devel python-cffi PyYAML  

## PIP installation
pip install --upgrade pip #to upgrade pip  
pip install --upgrade setuptools #to upgrade setuptools  
1. virtualenv ENV_NAME
2. source ENV_NAME/bin/activate  
          sudo apt-get install git python-dev #only if git and python-dev are needed  
          pip install ansible #to install latest stable version of ansible, offers multiple version installation  
          (or)  
          pip install git+https://github.com/ansible/ansible #to install latest developer version of ansible  

## Post installation checks
ansible all -i localhost, -c local -m ping  