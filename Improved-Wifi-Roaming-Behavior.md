**Problem statement:**

1. It takes too long for device to switch to another AP, when signal strength at AP was bad. i.e. switching to another BSS took several seconds from AP1 to AP2 when signal strength of AP1 was lower than AP2.

**Solution:** improve frequency scanning behavior in wpa_supplicant, and switch to best BSS in the network [wpa_supp_roamingFlow_diag_compact](https://github.com/sharmasadhna/mylearnings/blob/master/wpa_supp_roamingFlow_diag_compact.svg)

**Read:** How wpa_supplicant works, for overview of what is wpa_supp and how it works and how to build this
_**https://github.com/sharmasadhna/mylearnings/wiki/WIFi-Roaming-terminologies-and-project-problem-statement and https://github.com/sharmasadhna/mylearnings/wiki/wpa_supplicant**_