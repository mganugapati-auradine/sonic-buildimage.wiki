1. On your host VM install ansible
        sudo apt install ansible

2. Install pytest
sudo apt install python-pytest

3. Edit the ansible/inventory file and update the ansible_host and sonic_vm(ip, login/password). Here is a sample inventory file.
cat  inventory
all:
  children:
    sonic:
      children:
        sonic_latest:
    leaf_topo_1:
      hosts:
        switch1:
        switch5:
    ptf:
******      hosts:******
        ******ptf-1:******
          ******ansible_host: 127.0.0.1******
          ******ansible_connection: local******
    pdu:
      hosts:
        pdu-1:
          ansible_host: 192.168.9.2
          protocol: snmp
        pdu-2:
          ansible_host: 192.168.9.3

sonic_latest:
  hosts:
    switch1:
      ansible_host: 10.0.0.100
      sonic_version: v2
      sonic_hwsku: Force10-S6000
      pdu_host: pdu-1
    switch2:
      ansible_host: 10.0.0.101
      sonic_version: v2
      sonic_hwsku: ACS-MSN2700
      pdu_host: pdu-1
    switch3:
      ansible_host: 10.0.0.102
      sonic_version: v2
      sonic_hwsku: Force10-S6000
    switch4:
      ansible_host: 10.0.0.103
      sonic_version: v2
      sonic_hwsku: AS7512
      sonic_portsku: 32x40
      pdu_host: pdu-2
    switch5:
      ansible_host: 10.0.0.104
      sonic_version: v2
      sonic_hwsku: ACS-MSN2700
    **sonic-vs:**
      **ansible_host: 10.0.2.15**
      **ansible_user: admin**
      **ansible_password: YourPaSsWoRd**
      **sonic_version: vs**
      **sonic_hwsku: vs**



4. sudo apt update

5. sudo apt install sshpass

6. ansible -i inventory sonic-vs -m ping

5.