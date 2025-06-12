ssh to linux box:
ip address: 10.30.0.61
login: auralink
password: Aur@l1nk@1!

Build docker-ptf image /* This step can skipped for now because we built image and copied them to /data/docker_images */
1. git clone --recursive https://github.com/sonic-net/sonic-buildimage.git
2. cd sonic-buildimage
3. make configure PLATFORM=vs ;#takes about 1 hour or more
4. make target/docker-ptf.gz
5. docker load < docker-ptf.gz


Build docker-sonic-mgmt images /* This step can skipped for now because we built image and copied them to /data/docker_images */
1. git clone --recursive https://github.com/sonic-net/sonic-buildimage.git
2. cd sonic-buildimage
3. make configure PLATFORM=generic
4. make target/docker-sonic-mgmt.gz
5. docker load < docker-sonic-mgmt.gz

1. cd /data/mount_to_container 
2. git clone -b mganugapati/auralinks-202411 git@github.com:Auradine/sonic-mgmt.git
3.  docker run -it -d --name sonic-mgmt -v /var/run/docker.sock:/var/run/docker.sock -v $PWD:/var/AzDevOps docker-sonic-mgmt bash
4. docker exec -it sonic-mgmt bash
5. sudo su
6. cd /var/AzDevOps      ## You should see your sonic-mgmt repo here inside the container.
8. cd sonic-mgmt/ansible

If you want to clean up your previous configuration (just to be safe) please run remove-topo before running add-topo
1. Get the management interface name on the linux box on which you want the subinterfaces. You can get it from running the command "ifconfig -a" and lets calls it "enp23s0f0np0" for the time being.

remove-topo
1.  ./ansible/scripts/remove_add_vlan_interfaces_on_host.sh
2. ./testbed-cli.sh -m veos -k ceos remove-topo wistron_testbed ./scripts/password.txt -e ptf_imagetag=latest -vvvv -l STR-ACS-SERV-01

add-topo
1. export DOCKER_PTF_IMAGE_NAME=docker-ptf:latest
2. ./testbed-cli.sh -m veos -k ceos add-topo wistron_testbed ./scripts/password.txt -e ptf_imagetag=latest -vvvv -l STR-ACS-SERV-01

