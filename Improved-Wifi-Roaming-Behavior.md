**Problem statement:**

1. It takes too long for device to switch to another AP, when signal strength at AP was bad. i.e. switching to another BSS took several seconds from AP1 to AP2 when signal strength of AP1 was lower than AP2.

**Solution:** improve frequency scanning behavior in wpa_supplicant, and switch to best BSS in the network

**Read:** How wpa_supplicant works, and solution in detail
_**https://github.com/sharmasadhna/mylearnings/wiki/WIFi-Roaming-terminologies-and-project-problem-statement and https://github.com/sharmasadhna/mylearnings/wiki/wpa_supplicant**_