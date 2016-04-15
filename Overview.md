Mininet-WiFi is a fork of Mininet extended to support WiFi by adding virtulalized WiFi Stations (STAs) and Access Points (APs) based on the most common Linux wireless device driver, namely mac80211/SoftMac. The majority of Linux wireless drivers today use mac80211/SoftMac, which supports most of the features provided by wireless NICs and allows Mininet-WiFi to exercise fine-grained control over wireless network packets at a low layer. Mininet-Wifi is being developed as a clean extension of the high-fidelity Mininet emulator by adding the new abstractions and classes to support wireless NICs and emulated links while conserving all native lightweigth virtualization and OpenFlow/SDN features.

![Scheme](http://ramonfontes.com/mininetwifi/scheme.png)  
**Figure 1.** Mininet-WiFi's Scheme.   

## Structure  
mininet/**wifi.py** - general information related to mininet-wifi implementation      
mininet/**wifiAccessPoint.py** - all information related to AP  
mininet/**wifiAssociationControl.py** - Association Control techniques  
mininet/**wifiChannel.py** - link details (including interference)    
mininet/**wifiDevices.py** - configuration of real devices     
wifiEmulationEnvironment  
mininet/**wifiMeshRouting.py** - wireless mesh routing  
mininet/**wifiMobilityModels.py** - mobility models  
wifiParameters  
mininet/**wifiPlot.py** - how to plot graphs  
mininet/**wifiPropagationModels.py** - propagation models  
mininet/**vanet.py** - VANET networks  