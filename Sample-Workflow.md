###Creating Network:  
You can create a simple network (2 STAs and 1 AP) with this command:  
host$`mn --wifi --ssid=new_ssid --mode=g --channel=1`  

host$`mn --wifi` is mandatory and the other parameters are optional.  
You can also use just `mn` if you want to work with Mininet and not Mininet-WiFi.

###Changing Topology Size and Type:  
The default topology is a single Access Point connected to two Stations. You could change this to a different topo with --topo and pass parameters for that topology’s creation. For example, to verify all-pairs ping connectivity with one Access Point and five Stations:  
host$`sudo mn --wifi --test pingall --topo single,5`  

Another example, with a linear topology (where each Access Point has one host, and all Access Points connect in a line via wired media):    
host$`sudo mn --wifi --test pingall --topo linear,5`  

###Setting a position to Nodes (only for Stations and Access Points):  
You can add a station and set its position with: `sta1 = net.addStation( 'sta1', position='10,20,30' )` the position is determined by x,y,z (more details in examples/wifiPosition.py).    
  
Type mininet-wifi>`position sta1` to see the current position of sta1. You can also use mininet-wifi>`distance sta1 sta2` to see the distance between two nodes.  
  
Note: if the distance between sta and ap is greater than 30 meters they cannot associate by default  (that is normal). We are still working to provide better experience with the position of nodes.

###Verifying wifi properties (only for mobility scenarios):  
mininet-wifi>`info sta1`  

We have implemented the first propagation model and you can see the power received according the (_free-space path loss_) propagation model.
    
####Others useful commands:  
mininet-wifi>`py ap1.nAssociatedStations`  #to get the number of stations associated to AP1    
mininet-wifi>`py sta1.associatedAp`   #to get the AP that a specific station is associated    
mininet-wifi>`py sta1.frequency`   #to get the frequency   
mininet-wifi>`py sta1.txpower`   #to get the Tx Power  
mininet-wifi>`py sta1.rssi`   #to get the rssi   
mininet-wifi>`py sta1.ssid`   #to get the ssid  
mininet-wifi>`py sta1.inRangeAPs`  #to get the APs in range       
mininet-wifi>`py sta1.moveAssociationTo('sta1-wlan0', 'ap1')` #for changing the associated AP  
mininet-wifi>`py sta1.moveStationTo('40,20,40')` #for changing the position  
mininet-wifi>`py sta.setRange(100)` #for changing the signal range  

###Propagation Models   
The graphs presented below are result of a simple test between one station and one AP.  

####Expected results:  

![](https://github.com/ramonfontes/miscellaneous/blob/master/propagationModels/friis.png)   

![](https://github.com/ramonfontes/miscellaneous/blob/master/propagationModels/tworayground.png)   

![](https://github.com/ramonfontes/miscellaneous/blob/master/propagationModels/logdistance.png)   