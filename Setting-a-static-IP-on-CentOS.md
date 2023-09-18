How to set a static IP on CentOS:

first, you must create a file name /etc/sysconfig/network-scripts/ifcfg-eth0

When you open up that file, change BOOTPROTO = dhcp to BOOTPROTO = static

Then you need to set the IP address (IPADDR), the netmask (NETMASK), the default gateway (GATEWAY), and the DNS addresses (listed as DNS1, DNS2, DNS3, etc.)… you can add or remove DNS entries as needed. 

Be sure to save and close the file 

Enter the command sudo systemctl restart network

use the ifconfig command to see your updated IP address.

Sources: 
https://www.techrepublic.com/article/how-to-configure-a-static-ip-address-in-centos-7/ 
https://www.cyberciti.biz/faq/howto-setting-rhel7-centos-7-static-ip-configuration/