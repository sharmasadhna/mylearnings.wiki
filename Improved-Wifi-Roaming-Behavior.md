**Problem statement:**

1. It takes too long for device to switch to another AP, when signal strength at AP was bad. i.e. switching to another BSS took several seconds from AP1 to AP2 when signal strength of AP1 was lower than AP2.

**Solution:** 
1. In Settings application, customer will set the 
   1. frequencies for which they want to roam, 
   2. scanning period: how often they want to scan over a freq before switching to another BSS,
   3. thresholdValues for SNR (SignalToNoise Ratio) : threshold level (in dB) to switch to another BSS

2. WifiConnectivityManager.java : add User entered roaming frequencies for scanning --> modify setScanChannels(), startPeriodicSingleScan(), startPeriodicScan() (when screen is ON), Reduce MACROS for scanning interval from 20sec to 2sec, 

3. WifiStateMachine.java: Call, USer roaming methods (setAutoRoaming, setFrequency etc...) from WifiNative, it handles calling WifiConfigManager to add & enable n/w configs & reply to the message from the sender of outcome.
  
2. Read these values from the customer setting, into WifiStaHAl (frameworks/opt/net/wifi/*), to have user values passed to the lower level wpa_supplicant daemon. (Check Android Wifi stack diagram, WifiConfigManager also modified for USer entered values)

2. WifiNative.java : native calls for bringup/shutdown of supplicant daemon & for sending req to supplicant daemon

3. wpa_supplicant daemon, implements the roaming behavior, we modify the core logic to roam for frequencies entered by User, and switch to best BSS in the network [wpa_supp_roamingFlow_diag_compact](https://github.com/sharmasadhna/mylearnings/blob/master/wpa_supp_roamingFlow_diag_compact.svg)


**Read:** How wpa_supplicant works, for overview of what is wpa_supp and how it works and how to build this
_**https://github.com/sharmasadhna/mylearnings/wiki/WIFi-Roaming-terminologies-and-project-problem-statement and https://github.com/sharmasadhna/mylearnings/wiki/wpa_supplicant**_

<TODO: Add stack diagram>

https://innovativetechspace.wordpress.com/2015/02/24/wifi-architecture-and-flow-in-android/
 
frameworks/opt/net/wifi/service/java/com/android/server/wifi/*

**WifiConnectivityManager.java** : manages all connectivity related scanning activities
when screen is on/off; Wifi is connected/disconnected/on-demand; scan is initiated and scan results are passed to WifiNetworkSelector. WifiNetworkSelector, makes recommendation on which network to connect to.

**WifiStateMachine.java:** tracks state of Wifi connectivity, wifi on the android device supports 3 modes: Wifi client, SoftAP(hotspot) and P2P (Wifi-direct), (concurrent Wifip2P and Wifi works),  WifiStateMachine handles, Wifi Client and WifiP2P.

**WifiController** : controller for WifiStateMachine, check if current mode is STA/AP 

**WifiSettingsStore:** tracks settings including wifi toggle, airplane toggle, tethering toggle, scan mode toggle and provide API to figure out if Wifi should be on/off.

**WifiTrafficPoller:** Polls traffic on Wifi and notify apps listening on it

**XmlUtil.java:** utility methods for : 1. backup/restore wifi n/w data to/from cloud, 2. persisting wifi n/w data to/from disk
utility class to serialize/DE serialize obj to XML vice-versa, used by WifiConfigStore & WifibackupStore, (add roaming fields here)