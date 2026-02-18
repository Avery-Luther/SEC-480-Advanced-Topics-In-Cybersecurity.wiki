Ansible is a automation tool that utilizes yaml and ssh to do just about anything on large swaths of compute. 

# Installation
Run the following command to install all of the dependencies.

```
sudo apt install sshpass python3-paramiko git
```

Then run these to install the Ansible repository. 

```
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
```

Finally, install Ansible and confirm that it installed correctly.

```
sudo apt install ansible
ansible --version
```