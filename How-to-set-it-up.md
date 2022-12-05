Downloads:


## Victim01

Configure victim user
`useradd victim`

`usermod -aG wheel victim`

Install SSH (this is optional, it just makes working with osboxes easier.)

`sudo apt-get install sshd`


Download Virtual box version **VirtualBox 5.2.6.r120293** with a **Ubuntu Server 16.04.3** virtual box in it. 

Once that is set up, go into the settings on the ubuntu server virtual box and change the ram to 16mb instead of 32. This is because we need to abuse the VRAM within the virtual box and by reducing the amount of ram, we reduce how far we will have to travel to find a null pointer (NOP). 



![VirtualBox](https://user-images.githubusercontent.com/54885134/205616065-bd3e37a7-291f-4014-85d0-b313d9100ea0.png)


Once that is finished, turn the machine on and login. _The default login for osbox machines is User: osboxes password: osboxes.org_


For the purposes of this exercise, we will use the osboxes as the user on the pivot machine.

Now it is time to install both ssh and netcat (although incredibly rare, some ubuntu versions will come without netcat already installed)

`sudo apt-get install sshd && sudo apt-get install netcat -y`



