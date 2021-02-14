**Problem statement:**

1. It takes too long for device to switch to another AP, when signal strength at AP was bad. i.e. switching to another BSS took several seconds from AP1 to AP2 when signal strength of AP1 was lower than AP2.

**Solution:** 
1. In Settings application, customer will set the 
   1. frequencies for which they want to roam, 
   2. scanning period: how often they want to scan over a freq before switching to another BSS,
   3. thresholdValues for SNR (SignalToNoise Ratio) : threshold level (in dB) to switch to another BSS

2. Read these values from the customer setting, into WifiStaHAl (frameworks/opt/net/wifi/*), to have user values passed to the lower level wpa_supplicant daemon. (Check Android Wifi stack diagram, WifiConfigManager also modified for USer entered values)

3. wpa_supplicant daemon, implements the roaming behavior, we modify the core logic to roam for frequencies entered by User, and switch to best BSS in the network [wpa_supp_roamingFlow_diag_compact](https://github.com/sharmasadhna/mylearnings/blob/master/wpa_supp_roamingFlow_diag_compact.svg)


**Read:** How wpa_supplicant works, for overview of what is wpa_supp and how it works and how to build this
_**https://github.com/sharmasadhna/mylearnings/wiki/WIFi-Roaming-terminologies-and-project-problem-statement and https://github.com/sharmasadhna/mylearnings/wiki/wpa_supplicant**_