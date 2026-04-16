Ansible is an idempotent automation tool that utilizes yaml and ssh to do just about anything on large swaths of compute. This means that you define an end state with a playbook, then run that configuration against a set of endpoints to reach that end state. 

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
# Inventories
Inventories are where you define hosts and variables to be used with said hosts with specific playbooks
## Hosts
To set a host or group of hosts, use brackets to define a group name with IP's or host names underneath.
```
[vyos]
10.0.17.101
480-fw.avery.local
``` 
## Variables
Variables are set like so after an IP address or host name inside of an inventory
```
[vyos]
10.0.17.101 hostname=blue26-fw wanip=10.0.17.200 lanip=10.0.5.2 lan=10.0.5.0/24 nameserver=10.0.17.4 gateway=10.0.17.2
```

# Playbooks
Playbooks are a set of tasks in a yml file to be run against a set of hosts that are outlined in an inventory. Make sure to follow the YML format closely as even one extra space when indenting can cause errors.
## Variables
To use a variable from an inventory file, use two curly brackets with the variable name inside of it to substitute the variable. Make sure that your variable has a unique name from anything within the Ansible built in libraries as the double curly brackets can also be used to call things from there.

## Handling Passwords
To handle a password without putting anything into clear text use the `password` and `password_hash` functions from the built in Ansible library. Here is an example from Milestone 6.2. 
```
- name: set the password hash fact
  set_fact:
    passwordhash: "{{ password | password_hash('sha512') }}"
```
# Host Configuration
## VyOS

## Rocky Linux

## Ubuntu