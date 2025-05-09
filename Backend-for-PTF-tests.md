[Backend for PTF tests presentation](https://docs.google.com/presentation/d/1xFWAxOunpsz0v6dS5qmb8-_bSRFEf2NE/edit?slide=id.p4#slide=id.p4)


Action items from presentation:
**1. Is there an order in which we should run the ptftests so that we are compatible with other vendors ?**

There is no strict pre-defined order enforced for all the tests listed in the YAML structure you shared. The tests can typically be run independently or in parallel — unless they share or modify common system state. Most of the tests are self contained and stateless.

Here is a predefined order how some of our vendors are running. 

https://github.com/sonic-net/sonic-mgmt/blob/master/ansible/roles/test/vars/testcases.yml


**2. Are we testing oob / inband: **
No, not at this time. We are waiting for cables yet.


**3. Do we need to have a separate host controller and PTF host **
One machine runs both PTF container and orchestrates tests. It makes it simple to test and debug.

**4. How do we configure topology based? **
Configuring topologies for running different SONiC-based tests involves setting up the testbed definition, inventory, and required variables. This is done through a combination of testbed.yaml and inventory.yaml.

5. Draw topologies with details for T0 and T1


PTF - control plane vs dataplane tests 
Identify tests that can run in on t0 topology with existing equipment
sonic community tests — ? 
tl10 800 g ports?
topology for spytest — how many ixia ports?