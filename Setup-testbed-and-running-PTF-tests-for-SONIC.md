# 🧪 SONiC PTF Testbed Setup Guide

## 🔐 SSH Access to Linux Host

```
IP Address: 10.30.0.61  
Username:  auralink  
Password:  Aur@l1nk@1!
```

---

## 🛠️ Build `docker-ptf` Image *(Optional)*

> Skip this step if the image is already present at `/data/docker_images`.

```bash
git clone --recursive https://github.com/sonic-net/sonic-buildimage.git
cd sonic-buildimage
make configure PLATFORM=vs      # Takes about 1 hour
make target/docker-ptf.gz
docker load < docker-ptf.gz
```

---

## 🛠️ Build `docker-sonic-mgmt` Image *(Optional)*

> Skip this step if the image is already present at `/data/docker_images`.

```bash
git clone --recursive https://github.com/sonic-net/sonic-buildimage.git
cd sonic-buildimage
make configure PLATFORM=generic
make target/docker-sonic-mgmt.gz
docker load < docker-sonic-mgmt.gz
```

---

## 🚀 Start and Access `docker-sonic-mgmt` Container

```bash
cd /data/
mkdir /data/<YOUR_DIR>
cd /data/<YOUR_DIR>

# Clone custom sonic-mgmt branch
git clone -b auralinks-202411 git@github.com:Auradine/sonic-mgmt.git

# Go to tests/scripts and run the following commands to refresh the vlan interfaces(delete/add).
./sonic-mgmt/tests/scripts/remove_add_vlan_interfaces_on_host.sh 
(IMPORTANT: Change the BASE_IF, START_VLAN_ID, END_VLAN_ID in this file if needed, make sure the vlan ids don't conflict)

# Launch container
docker run -it -d --name <CONTAINER_NAME> \
  --network host \
  --cap-add=NET_ADMIN \
  --privileged \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v $PWD:/var/AzDevOps \
  docker-sonic-mgmt bash

# Enter container and switch to root
docker exec -it <CONTAINER_NAME> bash
sudo su

# Generate the SSH key and copy to the authorized_keys file on the same test server.
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa(This step should be done inside the sonic-mgmt container)
Copy id_rsa.pub to ~/.ssh/authorized_keys "outside" the container 
(This step could sound ridiculous but needed because the test server connects to itself).

# Navigate to sonic-mgmt repo
cd /var/AzDevOps/sonic-mgmt/ansible
```

---

## 🧹 Cleanup (Recommended before `add-topo`)

1. Identify the management interface name on your Linux host:
   ```bash
   ifconfig -a
   # Example: enp23s0f0np0
   ```

2. Run cleanup scripts:
   ```bash

   ./testbed-cli.sh -t <testbed_filename> -m veos -k ceos remove-topo <TOPO_NAME> ./password.txt   -e ptf_imagetag=latest -vvvv
   ```

---

## ➕ Add Topology

```bash
export DOCKER_PTF_IMAGE_NAME=docker-ptf:latest

./testbed-cli.sh -t <testbed_filename> -m veos -k ceos add-topo <TOPO_NAME> ./password.txt \
    -e ptf_imagetag=latest -vvvv
```


---


## ➕ Generate minigraph file and copy to DUT

```bash
1. Go inside the ansible folder of the sonic-mgmt repo inside the sonic-mgmt container (not outside)
2.   ansible-playbook -i veos config_sonic_basedon_testbed.yml --vault-password-file="./password.txt" -l "upscalelab1-spine2" -e testbed_name=wistron_testbed_t0_ngty-spine2 -e testbed_file=testbed-spine2.yaml -e vm_file=veos -e local_minigraph=true
3. The above script generates the minigraph file in the minigraph folder. This needs to be copied manually to /etc/sonic/minigraph.xml file on the DUT.

```


---





## ➕ Run a test

```bash
1. Go inside the tests folder inside the sonic-mgmt repo.

2. Run test --> bash ./run_tests.sh -d upscalelab1-spine1 -f <testbed_filename> -i ../ansible/veos -k debug -l debug -p logs -c "lldp/test_lldp_syncd.py::test_lldp_entry_table_after_syncd_orchagent" -n wistron_testbed_t0_ngty -e "--skip_sanity" -u

```
---




## ➕ Run github workflow
1. Change working directory to your cloned sonic-mgmt repo:
```
cd sonic-mgmt
```
2. Install gh on your laptop
3. List all workflows that are available in the repo using:
```
gh workflow list 
```
Please note: If your workflow is listed in above output, you can skip to Step 6.

4. If you are on a private branch and this is the first time you are running the workflow, it is possible your workflow won't be listed here. If this is the case, temporarily add a `push` trigger for your workflow like below, commit it to `.github/workflows/<workflowfile.yml>`
```
on:
  push:
    branches:
      - <branchname>
```
5. You can remove the push trigger and commmit the file
6. In order to trigger the workflow, run below command:

Without inputs:
```
gh workflow run <workflow-name> --ref=<branchname>
```

With inputs:
```
gh workflow run <workflow-name> --ref=<branchname> -F input1=value1 -F input2=value2
```
---






## ➕ Commands to run on DUT for LLDP tests

```bash
 for i in $(seq 0 8 248); do
>     port="Ethernet$i"
>     desc="Description for $port"
>     redis-cli -n 4 hset "PORT|$port" description "$desc"
>     echo "Set description for $port"
> done



```
---



## ➕ Commands to run on DUT for DHCP_RELAY tests

```bash

# Step 2: Create VLAN 105
sudo config vlan add 105

# Step 3: Assign IP to Vlan105
sudo config interface ip add Vlan105 10.30.5.1/24

# Step 4: Add Ethernet0 to VLAN 105 as untagged
sudo config vlan member add -u 105 Ethernet224

# Step 5: Enable DHCP relay feature (if not already enabled)
sudo config feature state dhcp_relay enabled

# Step 6: Add DHCP helper IP (replace with your server's IP)
sudo config dhcp_relay ipv4 helper add 105 10.30.5.74

# Step 7: Add route to the DHCP server
sudo ip route add 10.30.5.74 via 10.30.5.1 dev Vlan105





```
---
