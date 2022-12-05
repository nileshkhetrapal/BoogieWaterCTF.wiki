Downloads:


## Victim01
Before the VM can be powered on, we have to modify its network configuration. In VMWare, create a new VMnet _In this example, we are using VMnet8_ and make sure that it is connected via NAT. We do this to simulate solely having access to the PivotBox.  

Configure victim user
`useradd victim`

`usermod -aG wheel victim`

Install SSH (this is optional, it just makes configuring osboxes easier.)

`sudo apt-get install sshd`


Download Virtual box version **VirtualBox 5.2.6.r120293** with a **Ubuntu Server 16.04.3** virtual box in it. 

## Vbox Pivot

Once VirtualBox is downloaded, we need to add a machine and configure it. Go into the settings on the ubuntu server virtual box and change the ram to 16mb instead of 32. This is because we need to abuse the VRAM within the virtual box and by reducing the amount of ram, we reduce how far we will have to travel to find a null pointer (NOP). 


![VirtualBox](https://user-images.githubusercontent.com/54885134/205616065-bd3e37a7-291f-4014-85d0-b313d9100ea0.png)


**Before the machine can be powered on** the networking must be configured. We want our box to be able to communicate to the internet and to our attackers machine on the same network. For this, we will set the network adapter on the Vbox to be a host-only Adapter. This works for our simulation because presumably, the attacker does not have access to the target hypervisor. 

![2](https://user-images.githubusercontent.com/54885134/205616938-4201131e-67eb-4d26-b208-1271ed5f657b.png)


Once that is finished, turn the machine on and login. _The default login for osbox machines is User: osboxes password: osboxes.org_


For the purposes of this exercise, we will use the osboxes as the user on the pivot machine.

Now it is time to install both ssh and netcat (although incredibly rare, some ubuntu versions will come without netcat already installed)

`sudo apt-get install sshd && sudo apt-get install netcat -y`

Now the Pivot Box is all configured!



## Attacker
On another Ubuntu machine, make sure that you have access to the same VLAN as the Pivot Box. In this case, use Vmnet8.

![3](https://user-images.githubusercontent.com/54885134/205618398-ff40028e-c4aa-433b-9220-5ac598f65526.png)

As long as the attacker has SSH capabilities to the pivot box, it is all set up!