**Frequently Asked Questions (FAQs)**
***

* [Error message: IndexError: list index out of range](#errorindex)
* [Error message: IOError: [Errno 19] No such device](#errordevice)
* [Is it possible add more than one wireless interface in Stations?](#wirelessiface) 
* [Is handover supported by Mininet-WiFi?](#handover) 
* [What is the default mode of APs and STAs (a, b, g or n)?](#defaultmode)  
* [Which mobility models could I use?](#mobilitymodels)  
* [Which propagation models could I use?](#propagationmodels)  
  
  
***
<a name="errorindex"/>
### Error message: IndexError: list index out of range  
Run `sudo mn -c` to fix it.  

<a name="errordevice"/>
### Error message: IOError: [Errno 19] No such device   
Run `sudo mn -c` to fix it.  
  
<a name="wirelessiface"/>
### Is it possible add more than one wireless interface in Stations?
Yes, but you have to use a script and set a value to _wlans_ parameter. See [https://github.com/intrig-unicamp/mininet-wifi/blob/master/examples/multipleWlan.py](https://github.com/intrig-unicamp/mininet-wifi/blob/master/examples/multipleWlan.py).    

<a name="handover"/>
### Is handover supported by Mininet-WiFi?
Yes, it supports handover. There is an example in examples/handover.py    

<a name="defaultmode"/>
### What is the default mode of APs and STAs (a, b, g or n)?
The default mode is g.
  
<a name="mobilitymodels"/>
### Which mobility models could I use?  
The available models are: RandomWalk, TruncatedLevyWalk, RandomDirection, RandomWaypoint, GaussMarkov.  
  
<a name="propagationmodels"/>
### Which propagation models could I use?  
The available models are: FriisPropagationLossModel, TwoRayGroundPropagationLossModel and logDistancePropagationLossModel