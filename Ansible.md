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
