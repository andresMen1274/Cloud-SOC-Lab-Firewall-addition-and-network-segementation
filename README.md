# Cloud-SOC-Lab-Firewall-addition-and-network-segementation

The first thing that should be done is create a new subnet called secuirty-subnet. This is done by navigating to vnet -> select subnets -> create subnet and leave everything as defalut, but unselect enable private subnet. Next we will configure another network secuirty group this is done by searching network secuirty group -> create and go through the configurations. Now we will add a rule to the NSG to do this select the NSG -> inbound secuirty rules -> add. For source select my IP address, destination port ranges should be set to 22, protocol is set to TCP, and allow a 1000 priority then select add. 

<img width="1115" height="562" alt="image" src="https://github.com/user-attachments/assets/cb4dd857-c35d-47c0-8a7e-3a577ed3ce71" />

Now we will create the virtual machine to do this select virtual machine -> create -> virtual machine. Configure the virtual machine, but make sure to add it the secuirty-subnet that was created. Once it has been done select the virtual machine -> networking -> network settings -> network interface -> enable IP forwarding -> apply. We are going to create a route table for Internal subnet. Search route tables -> create.

<img width="487" height="417" alt="image" src="https://github.com/user-attachments/assets/e2e7a1c8-35db-421c-8729-7d2037743d20" />

The routing table should be configured as follows. 

<img width="721" height="597" alt="image" src="https://github.com/user-attachments/assets/702f2b62-a267-479a-a716-1470263a8a5d" />

After it has been configured select settings -> subnets -> add associate -> select the virtual network as well as the internal subnet. Do this configuration for the dmz-subnet as well. 
