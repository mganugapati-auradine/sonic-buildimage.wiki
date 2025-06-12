
🔐 SSH Access to Linux Host
IP Address: 10.30.0.61

Username: auralink

Password: Aur@l1nk@1!

🛠️ Build docker-ptf Image
(Optional – Can be skipped if prebuilt images are already available at /data/docker_images)

bash
Copy
Edit
git clone --recursive https://github.com/sonic-net/sonic-buildimage.git
cd sonic-buildimage
make configure PLATFORM=vs       # May take ~1 hour
make target/docker-ptf.gz
docker load < docker-ptf.gz
🛠️ Build docker-sonic-mgmt Image
(Optional – Can be skipped if prebuilt images are already available at /data/docker_images)

bash
Copy
Edit
git clone --recursive https://github.com/sonic-net/sonic-buildimage.git
cd sonic-buildimage
make configure PLATFORM=generic
make target/docker-sonic-mgmt.gz
docker load < docker-sonic-mgmt.gz
🚀 Start and Access docker-sonic-mgmt Container
bash
Copy
Edit
cd /data/mount_to_container
git clone -b mganugapati/auralinks-202411 git@github.com:Auradine/sonic-mgmt.git

docker run -it -d --name sonic-mgmt \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v $PWD:/var/AzDevOps \
    docker-sonic-mgmt bash

docker exec -it sonic-mgmt bash
sudo su
cd /var/AzDevOps/sonic-mgmt/ansible
You should now be inside the sonic-mgmt repo within the container.

🧹 Cleanup (Run before add-topo to reset previous config)
Identify Management Interface on the Linux host (e.g., enp23s0f0np0):

bash
Copy
Edit
ifconfig -a
Run Cleanup Scripts:

bash
Copy
Edit
./ansible/scripts/remove_add_vlan_interfaces_on_host.sh
./testbed-cli.sh -m veos -k ceos remove-topo wistron_testbed ../tests/scripts/password.txt \
    -e ptf_imagetag=latest -vvvv -l STR-ACS-SERV-01
➕ Add Testbed Topology
Set Docker PTF Image Environment Variable:

bash
Copy
Edit
export DOCKER_PTF_IMAGE_NAME=docker-ptf:latest
Add Topology:

bash
Copy
Edit
./testbed-cli.sh -m veos -k ceos add-topo wistron_testbed ../tests/scripts/password.txt \
    -e ptf_imagetag=latest -vvvv -l STR-ACS-SERV-01
Let me know if you'd like to add a section on troubleshooting, verifying setup, or next steps like running a test case.