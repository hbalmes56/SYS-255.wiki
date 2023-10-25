- installed DHCP server onto FS01
- Installed the tools to manage the DHCP server onto AD01
- I set the scope of the IP's that the DHCP could lease (10.0.5.9 - 10.0.5.30) and set 10.0.5.2 to default gateway
- Changed the static IP on WS01 to automatic
- After switching WKS01 to automatic, it connected to the internet and everything, but was not using the correct IP that was scoped. This is where I ran into problems. However, the internet was still up and WKS01 could still communicate with all the other servers.



- update: fixed the issue! soooo, for some reason, my original DHCP server wasn't actually deleted, even though I am pretty sure it was supposed to be. So I had to ssh into that server and deactivate it myself. Then voila, it worked.