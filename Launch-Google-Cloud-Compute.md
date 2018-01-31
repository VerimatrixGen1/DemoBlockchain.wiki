# Setup the Instance 

1. Sign up for [google compute on google cloud platform](https://cloud.google.com/compute/)
2. Go to [compute console](https://console.cloud.google.com/compute )
3. You may want to create a new project since firewall rules need to be modified and will be project-wide per default. Also, this helps to separate billing and usage. (may take a few minutes)  
4. Create Instance 
* Select higher processing tier for faster install and reduce later (with reboot) for cheaper operation
* For boot disc change to choose required OS (Ubuntu 14.04 LTS)  
* Allow http / https traffic **BRtoConfirm**
5. Set up the firewall rules as in [[Geth Installation]] by:
* See [google's description on how to use the firewall rules](https://cloud.google.com/vpc/docs/using-firewalls) and  [firewall rule configuration in google compute](https://cloud.google.com/vpc/docs/firewalls)

by starting with the [rules page](https://console.cloud.google.com/networking/firewalls/list) 
* select _"add rule"_
* open ports, specifying `tcp:30303;udp:30301` in the rules field
* ingress and egress ???  (egress in different tab) 
* select _"allow all source IP ranges"_  using `0.0.0.0/32`

5. open ssh window in browser to get access 
You wont’ be logged in as root but need root access in order to install git and clone the repository 

6.  Install git  - change to super user first (in order to install) 
* `sudo passwd`
* `sudo su`
* `apt-get install git` 

# For follwing the Install Wiki Instructions 
* proceed with other commands as in [install wiki](https://github.com/bradree13/ComplianceBlock/wiki/Geth-Installation) starting with: 
* `git clone https://github.com/bradree13/ComplianceBlock.git`

create a password 
* to create another window you’ll go to console and select SSH again. 
* to start miner change to su again using sudo su 