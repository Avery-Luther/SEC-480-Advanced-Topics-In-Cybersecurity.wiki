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
VyOS can be configured in two different ways. The first is to use a configuration file to replace the entire configuration. The second is to use the `vyos_config` module with individual commands. This is useful to edit the current configuration.
### Using a Configuration File
Here is an example from milestone 6:
```
- name: yvos network config
  hosts: vyos
  vars_prompt:
  - name: password
    prompt: enter your new vyos password
    private: true
  tasks:
    - name: set the password hash fact
      set_fact:
        passwordhash: "{{ password | password_hash('sha512') }}"
    - name: load vyos config from template
      become: yes
      template:
        src: config.boot.j2
        dest: /config/config.boot
        mode: "0775"
        owner: root
        group: vyattacfg
    - name: bounce and end
      become: yes
      shell: nohup bash -C "/user/bin/sleep 5 && /usr/sbin/shutdown -r now" &
```
And here is the corresponding config.boot.j2 configuration file:
```
interfaces {
	ethernet eth1 {
		address {{ wanip }}/24
	}
	ethernet eth0 {
		address {{ lanip }}/24
	}
	loopback lo {
	}
}
nat {
	source {
		rule 10 {
			outbound-interface eth0
			source {
				address {{ lan }}
			}
			translation {
				address masquerade 
			}
		}
	}
}
protocols {
	static {
		route 0.0.0.0/0 {
			next-hop {{ gateway }} {
			}
		}
	}
}

service {
	dns {
		forwarding {
			allow-from {{ lan }}
			listening-from {{ lanip }}
			name-server {{ nameserver }}
			system
		}
	}
	ssh {
		listen-address 0.0.0.0
	}
}
system {
	config-management {
		commit-revisions 100
	}
	console {
		device ttyS0 {
			speed 115200
		}
	}
	host-name {{ hostname }}
	login {
		user vyos {
			authentication {
				encrypted-password {{ passwordhash }}
				plaintext-password ""
			}
		}
	}
	name-server {{ nameserver }}
	ntp {
		server 0.pool.ntp.org {
		}
		server 1.pool.ntp.org {
		}
		server 2.pool.ntp.org {
		}
	}
	syslog {
		global {
			facility all {
				level info
			}
			facility potocols {
				level debug
			}
		}
	}
}
	
```

### Using a vyos_config 
Here is an example of using `vyos_config` from milestone 7:
```
- name: blue DHCP config
  hosts: vyos
  vars:
    ansible_network_os: vyos
    ansible_connection: network_cli
    ansible_python_interpreter: /usr/bin/python3
    ansible_user: vyos
  tasks:
    - name: blue DHCP config
      vyos_config:
        save: yes
        lines:
        - set service dhcp-server global-parameters 'local-address 10.0.5.2;'
        - set service dhcp-server shared-network-name BLUE1 authoritative
        - set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 default-router '10.0.5.2'
        - set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 domain-name 'blue1.local'
        - set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 lease '86400'
        - set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 name-server '10.0.5.5'
        - set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 range BLUE1-POOL start '10.0.5.75'
        - set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 range BLUE1-POOL stop '10.0.5.125'
```
## Linux
Linux is a little bit different from Vyos. You can run commands outright and place files onto the box, but there are also modules that can do a lot of that stuff for you.
### Running shell commands
Use the shell function with the command you want to run as a string. The poll and async functions in this case are used to advance the playbook without waiting for the box to come back online. Here is an example from milestone 7:
```
- name: bounce the box
  shell: "sleep 5 && shutdown -r now"
  become: yes
  async: 1
  poll: 0
```
### Creating and deleting files

Dropping and deleting files can be done with the file command. Path is the file path, state should either be touch for create or absent for delete, and mode is for file permissions. Here is an example from milestone 7:
```
- name: create sudoers file
  file:
    path: "/etc/sudoers.d/480"
    state: touch
    mode: 0440
  become: yes
```
### Modifying files
Files can be modified in a few ways. For this class I used the block in file and line in file functions. 

Block in file will add a block to the end of a file. Dest is the path of the file to be modified, create will create the file if it is not there, and block is the chunk of text that should be placed at the end of the file. Here is an example from milestone 7:
```
- name: Place new netplan file
  blockinfile: 
    dest: "/etc/netplan/00-installer-config.yaml"
    create: true
    block: | 
      network:
        ethernets:
          ens33:
            addresses:
              - {{ lan_ip }}/24
            nameservers:
              addresses:
                - {{ name_server }}
                - {{ gateway }}
            routes:
              -to: default
              via: {{ gateway }}
  become: yes
```
Line in file will place a line in a file if it is not there. Path is the file path and line is the line to be added. Here is an example from milestone 7:
```
- name : add host to hosts file
  lineinfile:
    path: /etc/hosts
    line: "127.0.1.1 {{ hostname }}"
  become: yes

```
### NMCLI
If you are using a redhat or rocky based distro, you can use the NMCLI function to change IP settings. Here is an example from milestone 7:
```
- name: run nmcli
  nmcli:
    conn_name: "{{ device }}"
    ip4: "{{ lan_ip }}/24"
    gw4: "{{ gateway }}"
    state: present
    type: ethernet
    dns4:
      - "{{ name_server}}"
      - "{{ gateway }}"
    method4: manual
  become: yes
```
### Setting hostnames
You can set a host name on most Linux systems with the hostname function. Here is an example from milestone 7:
```
- name: set hostname
  hostname:
    name: "{{ hostname }}" 
  become: yes
```
### Become (elevating privileges) 
Adding `become: yes` to the end of your play will run it as root.