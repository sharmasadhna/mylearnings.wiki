
 
# Problem statement:
Even when we have 2 network interfaces, wifi and Ethernet. By default only 1 is up at a time.

By default, Ethernet takes the priority over wifi. This is defined with interface scores, more the score high is the priority.

Our goal is to make a system, where both wifi and Ethernet can be up at the same time, of course for different purposes. Ex: we want wifi to browse internet and Ethernet to connect to a printer.

## Priority of different interface scores:  
The score of each interface is defined in different files. For the wifi, the score is calculated using a base score (60) balanced with the reception rate :`frameworks/base/core/java/android/net/NetworkAgent.java `:: WIFI_BASE_SCORE=60
(framework/opt/net/wifi/service/java/com/android/server/wifi/WifiScoreReport.java).

By default, ethernet interface has the best network score of 70 (net/ethernet/java/com/android/server/ethernet/EthernetNetworkFactory.java)

Telephony has the worst score of 50 (frameworks/opt/telephony/src/java/com/android/internal/telephony/dataconnection/TelephonyNetworkFactory.java).
 
## Which data goes to wifi network and which to Ethernet, decision factor?
In Linux and android, these things are different.  
<<<<<<<<<<<<<<<Add the image, for Linux connection and packet flow when both Ethernet and wifi are up 

In Android, packet flow through network interfaces is decided based on the routing table (ip routes) and routing rules.
We can add/modify/delete our own routes to routing table.
 
## What are routing table and routing rules?
 
 
 
## Changes done in project
1.	Make Wifi highest score, so wifi is the default connection. 

This is because, Ethernet is needed only for local tasks exg: printing and Wifi is for Browsing internet/ remote connections.
i.e. more applications for wifi, and hence make it default.

2.  Even though printer and DLTv72 both have devices connected to Ethernet with same subnet mask, packets cannot flow without default gateway/router in android (This is different than Linux concept).

Because of this we need manipulation of routing rules and tables.
This is done with patch: ~/android_9/frameworks/base/core/java/com/android/server/ConnectivityService.java

` `
`if(!newNetwork.networkInfo.getTypeName().equals("Ethernet")){`

               `AdvExec.execAsync("try_remove_eth_dual.sh && try_eth_dual.sh");`

 `}`
 

•	Script ("/system/bin/try_eth_dual.sh) read configuration done in Settings app, Ethernet static/dhcp, written in /data/user_de/0/com.android.settings/files/eth_dual.cfg

•	For static Ip, execute /system/bin/udhcpc_full.script, client to dhcp server.

Details for above scripts are in : https://github.com/sharmasadhna/mylearnings/wiki/android-wifi-ethernet-coexistence



## STORY:

Linux networking, route (route –n ) decide where packet will be forwarded, 
When DLTv72 connected via different n/w gateways/switches for Wifi and Ethernet, things are easy

Ex: Dltv72 print, destIP “192.168.43.235”, as per routing table route to send packet is eth0 “192.168.43.244”

![](https://github.com/sharmasadhna/mylearnings/blob/master/dual_eth1.JPG)









### Issue is below Image, where :

![](https://github.com/sharmasadhna/mylearnings/blob/master/dual_eth2.JPG)

When DLTv72 connected to 1 switch for Wifi and Ethernet, and all devices are on same network, Then where to send the packet? 

Here comes the IP rule priority concept:

Route from routing table is choosen based on rules: (ip rule) https://unix.stackexchange.com/questions/377333/routing-rule-selection 
1.	Lowest priority route is chosen
2.	In case prio is same  route added 1st in the table is chosen

Ex: Dltv72, print, destIP “192.168.178.35”, as per routing table route to send packet is eth0 (“192.168.178.34”) or can be wlan0 (“192.168.178.36”) both.

However, since we made Wifi as the default interface, wlan route is the default route, and all packets including printing will go to this….

### Solution:  Add eth0 with lower priority to the routing table. Therefore, whenever a local packet comes it will be 1st sent to eth0, i.e. when dest IP “192.168.178.x” it will go to eth0 and if it’s for outside network, i.e internet browsing it will go to wlan0.
 https://www.raspberrypi.org/forums/viewtopic.php?t=278033 also have similar problem











### Steps in creating routing table and rule:
1.	#delete all rules from table and flush the table
while ip rule delete from 0/0 to 0/0 table 11 2>/dev/null; do true; done 
ip route flush table 11    
2.	Add table with lower prio and add interface to table
ip rule add prio 4000 table 11        # why 4000 and 11 only, 11 maybe do not matter, just a custom name, and 4000 because we checked for wlan priority is much higher than 10000, so just a random smaller value?
ip route add $SUBNET dev eth0 table 11

