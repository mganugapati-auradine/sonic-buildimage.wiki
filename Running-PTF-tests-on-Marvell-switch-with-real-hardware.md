
On the Linux machine::::
1. git clone https://github.com/sonic-net/sonic-mgmt.git
2. cd sonic-mgmt
3. python3 -m venv sonic-venv
4. source sonic-venv/bin/activate
5. [Here](https://docs.google.com/document/d/1R6mXdrJ3tZD-NPmPSp41chE68eQjmfwoL9PJOY6b764/edit?usp=sharing) is a sample requirements.txt file
6. pip install -r requirements.txt
7. [Here](https://docs.google.com/document/d/12g8u4b-2QWLOVPlV6AXYEdGeXAAGNYRD2NjXidfmpAo/edit?usp=sharing) is a sample ansible/inventory file
8. Start the ptf container

   8.1 Create  ansible/roles/test/files/ptftests/Dockerfile with [this](https://docs.google.com/document/d/1DyupedVniIg41q0H5GO_WLzGN5eooqcknotj13zTE_g/edit?usp=sharing) content

   8.2 cd ansible/roles/test/files/ptftests

   8.3 docker build -t ptf .

   8.4 docker run --name ptf -dit --rm --net=host --cap-add=NET_ADMIN ptf

   8.5 docker ps | grep ptf


9. [Here](https://docs.google.com/document/d/1TX0MEC8vZ8TbydHNZ72tbYIvoFvCH6i4U3UWvAGt4Gc/edit?usp=sharing) is a sample ansible/testbed.yaml file

    9.1 You can determine your sonic_hwsku from: sonic-cfggen -d -v 'DEVICE_METADATA["localhost"]["hwsku"]'

    9.2 t0 is short for Topology 0, which is the most basic and commonly used testbed topology in SONiC. 

                +-------------------+
                |      PTF Host     |
                |  (test generator) |
                +-------------------+
                   |  |  |  |  |  |
                   v  v  v  v  v  v
          +----------------------------------+
          |             SONiC DUT            |
          |       (Your Marvell switch)      |
          +----------------------------------+
    8.3 Here are the different topologies supported on SONIC.
        
        t0 | Single ToR + Hosts | General testing (routing, ACL, telemetry)
        t1 | Leaf-Spine (ECMP) | Route scaling, ECMP, multi-device testing
        dualtor | Redundant ToRs with MUX | High availability, switchover tests
        t0-64, t0-116 | High-density ToR | Scaling & stress testing
        t1-lag, t0-lag | Same as t0/t1, with LAGs | LAG behavior, hashing
        ptf32, ptf64 | Just PTF container sizes | Used with above
    8.4 The ptf_ip comes from docker inspect ptf | grep IPAddress

9. 
 






















Create a virtual environment:::
sudo apt update
sudo apt install python3-venv -y
cd ~
python3 -m venv sonic-venv
cd pip install --upgrade pip setuptools
pip install pytest natsort paramiko scapy jinja2 netaddr requests allure-pytest texttable tabulate numpy ipaddr
pip install pyyaml

pip install six
pip install ansible
pip install psutil
pip install netmiko
pip install pexpect
pip install ptf
pip install grpcio

pip install nnpy
sudo apt-get update
sudo apt-get install libnanomsg-dev
pip install decorator

cat > ../ansible/testbed.csv <<EOF
conf-name,group-name,topo,ptf_image_name,ptf,ptf_ip,ptf_ipv6,server,vm_base,dut,comment
vms-sonic-vs,vms,t0,ptf-sai-1,ptf-1,10.0.0.200,,server-1,,sonic-vs,Local testbed with SONiC + PTF on same VM
EOF

export TEST_INTERFACE_SKIP_CONFIG_DB=True

def critical_services_tracking_list(self):
    return []

mkdir -p ../ansible/host_vars

cat > ../ansible/host_vars/sonic-vs.yml <<EOF
basic_facts:
  hwsku: Force10-S6000
  asic_type: broadcom
  platform: x86_64-kvm_x86_64-r0
EOF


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

sudo apt-get install bridge-utils uml-utilities
2. Create Tap Interface and Bridge (host)
Run once per boot, or create a script like create_sonic_bridge.sh:

bash
Copy
Edit
#!/bin/bash

# Create bridge
sudo ip link add name br0 type bridge
sudo ip link set br0 up

# Create tap interface
sudo ip tuntap add dev tap0 mode tap user $(whoami)
sudo ip link set tap0 up
sudo ip link set tap0 master br0


4. sudo apt update

5. sudo apt install sshpass

6. ansible -i inventory sonic-vs -m ping
You should get a screen like this 
sonic-vs | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}

7. vi ansible/testbed.csv and edit it to this file
(sonic-venv) mganugapati@SONICVM:~/sonic-mgmt/tests (master)$ cat  ../ansible/testbed.csv
conf-name,group-name,topo,switches,ptf_image_name,ptf
vms-sonic-vs,vms,t0,sonic-vs,ptf-sai-1,ptf-1

8. pip3 install --user --upgrade pytest

9. pip3 install --user natsort

10. pip3 install --user natsort paramiko scapy jinja2 netaddr requests

11. pip3 install --user \
    pytest \
    natsort \
    paramiko \
    scapy \
    jinja2 \
    netaddr \
    requests \
    allure-pytest \
    texttable \
    tabulate \
    numpy \
    ipaddr


12. CREA