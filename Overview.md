Mininet-WiFi is a fork of Mininet extended to support WiFi by adding virtulalized WiFi Stations (STAs) and Access Points (APs) based on the most common Linux wireless device driver, namely mac80211/SoftMac. The majority of Linux wireless drivers today use mac80211/SoftMac, which supports most of the features provided by wireless NICs and allows Mininet-WiFi to exercise fine-grained control over wireless network packets at a low layer. Mininet-Wifi is being developed as a clean extension of the high-fidelity Mininet emulator by adding the new abstractions and classes to support wireless NICs and emulated links while conserving all native lightweigth virtualization and OpenFlow/SDN features.

![Scheme](http://ramonfontes.com/mininetwifi/scheme.png)  
**Figure 1.** Mininet-WiFi's Scheme.   

## Structure   
mininet/**wifiAccessPoint.py** - all information related to AP  
mininet/**wifiAssociation.py** - association Parameters  
mininet/**wifiAssociationControl.py** - Association Control techniques  
mininet/**wifiChannel.py** - link details (including interference)    
mininet/**wifiDevices.py** - configuration of real devices     
mininet/**wifiMeshRouting.py** - wireless mesh routing  
mininet/**wifiMobility.py** - mobility parameters  
mininet/**wifiMobilityModels.py** - mobility models  
mininet/**wifiModule.py** - module parameters  
mininet/**wifiParameters.py** - wifi parameteres   
mininet/**wifiPlot.py** - how to plot graphs  
mininet/**wifiPropagationModels.py** - propagation models  
mininet/**vanet.py** - VANET networks  