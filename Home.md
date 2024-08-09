For a VM to have outbound internet access; we dont need a Public IP or NAT G/W. 

Should match the VNet you want to use the Nat G/W

Traffic from multiple devices with in a subnet with in the VNet will be able to go out from the NAT G/W and have the public IP address associated to the NAT G/W.

Single IP across multiple devices. 

Public IP - Choose Public IP.

Public Prefix - If required to use contiguous section of Public IP Address.

NAT G/W Attach to a VNet and SubNet (one or more subnets) with in the VNet.

When attached to a subnet The Nat G/W will automatically update the Outbound internet path way for the subnet so that all the deices for the subnet will be start using it. 

Custom Routes for NAT Way ( Not required it will be managed automatically) 


 