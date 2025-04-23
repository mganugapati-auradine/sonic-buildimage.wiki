
On the Linux machine::::

0. export SONIC_ROOT=$(pwd)
1. git clone https://github.com/sonic-net/sonic-mgmt.git
2. cd sonic-mgmt
3. python3 -m venv sonic-venv
4. source sonic-venv/bin/activate
5. [Here](https://docs.google.com/document/d/1R6mXdrJ3tZD-NPmPSp41chE68eQjmfwoL9PJOY6b764/edit?usp=sharing) is a sample requirements.txt file
6. pip install -r requirements.txt
7. [Here](https://docs.google.com/document/d/12g8u4b-2QWLOVPlV6AXYEdGeXAAGNYRD2NjXidfmpAo/edit?usp=sharing) is a sample ansible/inventory file
8. find ./tests -type f -name "*.py" -exec sed -i 's/from netmiko\.ssh_exception/from netmiko/g' {} +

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

9. export ANSIBLE_LIBRARY=$SONIC_ROOT/ansible/library
10. export ANSIBLE_MODULE_UTILS=$SONIC_ROOT/ansible/module_utils
11. Create the below two files
$SONIC_ROOT/ansible/host_vars/sonic-marvell.yml 
$SONIC_ROOT/ansible/group_vars/sonic/sonic-marvell.yml
with the below content

sonic_hwsku: dbmvtx9180_64x100G
sonicadmin_user: admin
sonicadmin_password: "auradine "

sonicadmin_user: admin
sonicadmin_password: "auradine "


11. cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
12. chmod 600 ~/.ssh/authorized_keys
13 env.gnmi_port = 9339



13. vi ansible/group_vars/sonic/sonic-marvell.yml and add 

Enable passwordless sudo inside the PTF container
Access the PTF container:

bash
Copy
Edit
docker exec -it ptf bash
Run:

bash
Copy
Edit
echo "root ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

apt update
apt install -y sudo

 echo 'ubuntu ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ptfhost



Add this import at the top of your tests/conftest.py file, near the other imports:

python
Copy
Edit
from tests.common.errors import RunAnsibleModuleFail

vi tests/conftest.py
@pytest.fixture(scope="module")
def gnxi_path(ptfhost):
    """
    Determine the correct gnxi path based on the docker-ptf image version.
    Newer images use /root/gnxi, older ones use /gnxi.
    """
    preferred_path = "/root/gnxi/"
    fallback_path = "/gnxi/"

    try:
        result = ptfhost.stat(path=preferred_path)
        if result["stat"].get("exists") and result["stat"].get("isdir"):
            return preferred_path
    except RunAnsibleModuleFail:
        logger.warning(f"Permission denied or path not found: {preferred_path}. Falling back to {fallback_path}")

    return fallback_path



14. "TELEMETRY": {
    "gnmi": {
        "client_auth": "false",
        "port": "9339"
    }
}


15. Make sure gnmi_cli is installed inside PTF container
16. install other dependencies

docker exec -it <ptf-container-name> bash
apt update
apt install -y procps







