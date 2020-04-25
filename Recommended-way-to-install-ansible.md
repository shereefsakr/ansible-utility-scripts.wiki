# Recommended way to install ansible

## Prerequisites for the ansible server (If the server is a Windows 10 installation)
*Tested on Windows 10 Home*
* Install Ubuntu 18.04 LTS WSL (Windows Subsystem for Linux) from the Microsoft Store
* Open Ubuntu WSL
* Run the following commands

      sudo apt-get update
      sudo apt-get install python3 git
      sudo apt-get install python3-pip --fix-missing
      sudo pip3 install ansible
      pip3 install pywinrm
      pip3 install pywinrm[credssp]
      
## Prerequisites for the ansible server (If the server is an Ubuntu installation)
*Tested on Ubuntu 18.04.4 LTS*

to be able to run the ansible script you will have to run the following commands as prerequisites first

      sudo apt-get install python3 python3-pip git
      sudo pip3 install ansible
      
      ## Only if you are going to target a remote machine
      sudo apt-get install sshpass


## Prerequisites for the ansible target (If the target is a Windows 10 installation)
* Install [Remote Server Administration Tools for Windows 10](https://www.microsoft.com/en-us/download/details.aspx?id=45520)
* Open Powershell as administrator
* Run the following commands:

      Install-PackageProvider chocolatey
      Set-ExecutionPolicy RemoteSigned

* Download the following script and run it in Powershell as administrator [ConfigureRemotingForAnsible.ps1](https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1)
