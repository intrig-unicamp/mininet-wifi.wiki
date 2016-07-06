### Installing Mininet-WiFi on virtual machine from SDN Hub 

Download VM (ova) from http://sdnhub.org/tutorials/sdn-tutorial-vm/ 

####Issues: 

1. Multiple Directories get flagged for fatal error: 
    * fatal: destination path 'openflow' already exists and is not an empty directory.
        1. mv openflow old-openflow
        2. rerun install.sh
    * E: Unable to locate package openvswitch-testcontroller 
      Failed - skipping openvswitch-testcontroller


    

 Installing Mininet-WiFi requires that several directories be removed as the setup script will fail and cancel if these directories are detected and already contain contents. 

    E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem.

2. 