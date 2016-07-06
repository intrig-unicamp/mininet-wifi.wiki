### Installing Mininet-WiFi on virtual machine from SDN Hub 

Download VM (ova) from http://sdnhub.org/tutorials/sdn-tutorial-vm/ 

####Issues: 

1. Interrupted dpkg:
    * E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem.

2. Multiple Directories get flagged for fatal error: 
    *Installing Mininet-WiFi requires that several directories be removed as the setup script will fail and cancel if these directories are detected and already contain contents.
    1. fatal: destination path 'openflow' already exists and is not an empty directory.
        * mv openflow old-openflow
        * rerun install.sh

3. Unable to load packages
    * E: Unable to locate package openvswitch-testcontroller 
      Failed - skipping openvswitch-testcontroller

4. Need to know the version of Ubuntu being used: 
    * )$ lsb_release -a

    `No LSB modules are available.`
    `Distributor ID:	Ubuntu`
    `Description:	Ubuntu 14.04.4 LTS`
    `Release:	14.04`
    `Codename:	trusty`



