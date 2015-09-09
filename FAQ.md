**Frequently Asked Questions (FAQs)**
***

* [Could I set any label for APs and STAs?](#label) 
* [Is it possible add more than one wireless interface for Stations?](#wirelessiface) 
* [Is handover supported by Mininet-WiFi?](#handover) 
* [What is the default mode of APs and STAs (a, b, g or n)?](#defaultmode)  
* [Which mobility models could I use?](#mobilitymodels)  
* [Why Do I need to set up wirelessRadios?](#wirelessradios) 
  
  
***
<a name="label"/>
### Could I set any label for APs and STAs?
No, you could not set a different label for APs and STAs.   
  
<a name="wirelessiface"/>
### Is it possible add more than one wireless interface for Stations?
Yes, but you have to use a script and set up a value for wirelessRadios. This value needs to be equals to total number of wireless interfaces which the topology has.

<a name="handover"/>
### Is handover supported by Mininet-WiFi?
Yes, it supports handover. There is an example in examples/handover.py    

<a name="defaultmode"/>
### What is the default mode of APs and STAs (a, b, g or n)?
The default mode is g.
  
<a name="mobilitymodels"/>
### Which mobility models could I use?  
The available models are: RandomWalk, TruncatedLevyWalk, RandomDirection, RandomWaypoint, GaussMarkov.  
  
<a name="wirelessradios"/>
### Why do I need to set up wirelessRadios?
The variable wirelessRadios is necessary cause Mininet-WiFi needs to know how many wireless interfaces the environment should have before starting. The value of wirelessRadios could be more than wireless devices that the environment has but never smaller than that.