#Table of Contents#
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Installation for end users](#installation-endusers)
* [Installation for developers](#installation-developers)
* [Configuration](#configuration)
* [How to use it](#how-to-use-it)
* [Additional documentation](#additional-documentation)

#<a name="introduction"></a>Introduction#

Next figure shows a general diagram of a datacenter controlled by openvim. It is possible to distinguish the two different components of the openvim SW:
- openvimd (openvim server)
- openvim (openvim CLI client)

<div style="text-align: center">
<img src="https://github.com/nfvlabs/openvim/raw/master/images/openvim-datacenter.png" alt="openvim datacenter" height="500"/></div>
External components are managed by openvimd. Compute nodes and image storage are directly managed by openvimd, while switches are indirectly managed by openvimd. There is an Openflow Controller (OFC) controlling the switches, and openvimd interacts with the OFC.

#<a name="requirements"></a>Requirements#

For a simple setup to have openvim, two physical servers, both in the same LAN, are required to create a minimal setup for NFV:

- One server would be the **controller node**, where openvim will run. In this node, an Openflow controller will also run. No special requirements are needed to run it. It could run in a VM instead of consuming a whole server. 
- The other server would be a **compute node** where the VMs will be deployed. This server must be a Linux system (e.g. RedHat 7.0, CentOS 7.0, Ubuntu Server 14.04), 64bits OS with KVM, qemu and libvirt. In order to get the maximum performance, compute nodes must be configured following these [[guidelines|Compute node configuration]]. Openvim has been tested with servers based on Xeon E5-based Intel processors with Ivy Bridge architecture. Although it might work with Intel Core i3, i5 and i7 families, no tests have been carried out with servers based on those processors.

**Note**: You can test the entire API and CLI without a compute node nor an Openflow controller, running openvim in 'mode: **test**'. But take into account that in this mode, no VMs will be actually deployed. 

For a full NFV setup, ready for data plane VNFs, extra requirements are needed:

- Compute nodes must have 10GE interfaces with SR-IOV capabilities. Suitable NICs are, for instance, Intel X520 NICs.
- An Openflow switch with 10GE interfaces is required to interconnect the compute nodes, allowing VM interconnection at switch level while using passthrough or SR-IOV.

#<a name="installation-endusers"></a>Installation for end users#

##<a name="automatic-installation"></a>Automatic installation##

You can download and run an Ubuntu Server LAMP and run the installation script providing the database user and password. For example:

- Download a [Ubuntu Server 14.04 LTS](http://virtualboxes.org/images/ubuntu-server/) (ubuntu/reverse). Run the VM and from inside execute the command:

        wget https://github.com/nfvlabs/openvim/raw/v0.4/scripts/install-openvim.sh
        chmod +x install-openvim.sh
        sudo ./install-openvim.sh [<database-root-user> [<database-root-password>]]
        #NOTE: you can provide optionally the DB root user and password.
- Other tested distributions are [Ubuntu Desktop 64bits 14.04.2 LTS](http://sourceforge.net/projects/osboxes/files/vms/vbox/Ubuntu/14.04/14.04.2/Ubuntu_14.04.2-64bit.7z/download) (osboxes/osboxes.org), [CentOS 7](http://sourceforge.net/projects/osboxes/files/vms/vbox/CentOS/CentOS_7-x86_64.7z/download) (osboxes/osboxes.org)

##<a name="manual-installation"></a>Manual installation##

- Install the following packages in the controller node: *mysql, python-yaml, python-libvirt, python-bottle, python-mysqldb, python-jsonchema, python-paramiko, python-bs4,  python-argcomplete, git, screen*.

    - In RedHat/Fedora/CentOS:

            #perhaps epel repository need to be installed: 'yum install epel-release; yum repolist'
            sudo yum install git screen wget PyYAML libvirt-python MySQL-python \
            python-jsonschema python-paramiko python-argcomplete python-requests python-devel
            sudo easy_install bottle
    - In Ubuntu/Debian:

            sudo apt-get install git screen wget python-yaml python-libvirt python-bottle \
            python-mysqldb python-jsonschema python-paramiko python-argcomplete python-requests

- Clone the git repository and checkout the last release (v0.4):

        git clone https://github.com/nfvlabs/openvim.git openvim
        git checkout v0.4

- Database creation and initialization
	- Create the two databases

			mysqladmin -u root -p create vim_db
			mysqladmin -u root -p create mano_db

	- Grant access privileges from localhost. Go to mysql console and use the following commands to create user vim and nfvo, and grant privileges to the databases:
		
			mysql> CREATE USER 'vim'@'localhost' identified by 'vimpw';
			mysql> GRANT ALL PRIVILEGES ON vim_db.* TO 'vim'@'localhost';
			mysql> CREATE USER 'mano'@'localhost' identified by 'manopw';
			mysql> GRANT ALL PRIVILEGES ON mano_db.* TO 'mano'@'localhost';       

	- Edit SQL database VIM files [[host_ranking.sql|openvim usage#host_ranking.sql]] and [[of_ports_correspondence.sql|openvim usage#of_ports_correspondence.sql]]

	- Initialize both databases

			openvim/database_utils/init_vim_db.sh   -uvim -pvimpw
			openmano/database_utils/init_mano_db.sh -umano -pmanopw
- Download **floodlight-0.90** Openflow controller and install it following these [[instructions|Floodlight installation]]. **Note**: not needed in '**test**' or '**host only**' mode. Take into account that an Openflow switch is also needed to run the '**normal**' mode. 

- openmano-gui web instalation at URL (http://localhost/**openmano**)

        #allow apache user 'www-data'(Ubuntu)/'apache'(RedHat,CentOS) grant access to the files, changing user owner
        sudo chown -R www-data ./openmano-gui       #or 'apache' for other distributions
        #create a link 
        sudo ln -s /<path...>/openmano-gui /var/www/html/openmano
        #if web can not be loaded check:
        #   Web service is running: 'sudo service apache2(or httpd) start'
        #   Access permissions, e.g. parent directories have 'x' flag for others:
        #       'sudo chmod o+x parent_folders'
        #   check SElinux access for Redhat, Centos distributions:
        #       sudo  chcon -R --reference=/var/www ./openmano-gui 
        #   run 'sudo tail /var/log/apache2/error.log' (or 'sudo tail /var/log/httpd/error_log') to get clues on the problem
        #   in case web server fails sending commands to openmano revise iptables (or firewalld) on running port (e.g. 9090)

- It is useful to configure arg-complete and put in the path the openvim and openmano clients

        #creates a bin folder and links to openmano and openvim files inside /home/user/bin folder
        mkdir -p ~/bin           #this folder is in the PATH for most Linux distributions
        ln -s ${PWD}/openmano/openvim/openvim   ~/bin/openvim
        ln -s ${PWD}/openmano/openmano/openmano ~/bin/openmano
        #configure argautocomplete for this user
        mkdir -p ~/.bash_completion.d
        activate-global-python-argcomplete --dest=/home/${USER}/.bash_completion.d
        #execute . .bash_completion.d/python-argcomplete.sh at login. Add to .bashrc
        echo ". /home/${USER}/bash_completion.d/python-argcomplete.sh" >> ~/.bashrc

#<a name="installation-developers"></a>Installation for developers#

##<a name="automatic-installation-developers"></a>Automatic installation##

You need to follow the same procedure as for the end users. The only change is that you download the installation script from the master branch:

        wget https://github.com/nfvlabs/openvim/raw/master/scripts/install-openvim.sh
        chmod +x install-openvim.sh
        sudo ./install-openvim.sh [<database-root-user> [<database-root-password>]]
        #NOTE: you can provide optionally the DB root user and password.

##<a name="manual-installation-developers"></a>Manual installation##
You need to follow the same procedure as for the end users. The only change is that you don't need to checkout the branch of the last release. When cloning git repository, just do the following:
        git clone https://github.com/nfvlabs/openvim.git openvim

#<a name="configuration"></a>Configuration and Running#

In case you want to use openstack as a VIM, follow [[this link|using openstack as a VIM]]

##Floodlight OpenFlow controller configuration##

- Go to scripts folder and edit the file **flow.properties** setting the appropriate port values
- Start FloodLight

        service-openvim floodlight start
        #it creates a screen with name "flow" and start on it the openflow controller
        screen -x flow                             # goes into floodlight screen
        [Ctrl+a , d]                               # goes out of the screen (detaches the screen)
        less openvim/logs/openflow.0

##Openvim server configuration##

- Go to openvim folder and edit [openvimd.cfg](https://github.com/nfvlabs/openvim/raw/master/openvim/openvimd.cfg).
Note: by default it runs in 'mode: **test**' where no real hosts neither openflow controller are needed. You can change to 'mode: **normal**', or 'mode: *host only*' (no openflow controller is needed)
- Start openvim server

        service-openvim vim start
        #it creates a screen with name "vim" and starts inside the "./openvim/openvimd.py" program
        screen -x vim                              # goes into openvim screen
        [Ctrl+a , d]                               # goes out of the screen (detaches the screen)
        less openvim/logs/openvim.0

##Openvim client configuration##
All actions need to be conveyed through the openvim client. 

- Let's configure the openvim CLI client. Needed if you have changed the openvimd.cfg file

        ./openvim config                           # show openvim related variables
        
        #To change variables run
        export OPENVIM_HOST=<http_host of openvimd.cfg>
        export OPENVIM_PORT=<http_port of openvimd.cfg>
        export OPENVIM_ADMIN_PORT=<http_admin_port of openvimd.cfg>
        
        #You can insert at .bashrc for authomatic loading at login:
        echo "export OPENVIM_HOST=<...>" >> /home/${USER}/.bashrc
        ...

##Adding compute nodes##
- Let's attach compute nodes

  In '**test**' mode we need to provide fake compute nodes with all the necessary information:

        ./openvim host-add test/hosts/host-example0.json 
        ./openvim host-add test/hosts/host-example1.json 
        ./openvim host-add test/hosts/host-example2.json 
        ./openvim host-add test/hosts/host-example3.json 
        ./openvim host-list                        #-v,-vv,-vvv for verbosity levels

  In '**normal**' or '**host only**' mode, the process is a bit more complex. First, you need to configure appropriately the host following these [[guidelines|Compute node configuration]]. Then:

         ./openvim host-add                      #answer the questions
         #difficult to work the first time, be patient :-)
  <a name="add_host"></a>If fails, you can try this other method:

         #copy ./scripts/host-add.sh and run at compute host for gather all the information
         ./host_add.sh <user> <ip_name> >> host.yaml

         #NOTE: If the host contains ethernet ports connected to the openflow switch for dataplane,
         # the switch port where are connected information must be provided manually, 
         # otherwise these interfaces cannot be used. Follow one of two methods:
         #   1) Fill ./openvim/database_utils/of_ports_pci_correspondence.sql ...
         #   ... and load with mysql -uvim -p vim_db < ./openvim/database_utils/of_ports_pci_correspondence.sql
         #   2) or add manually this information at generated host.yaml with a 'switch_port: <whatever>' 
         #   ... entry at 'host-data':'numas': 'interfaces' 

         #copy this generated file host.yaml to the openmano server, and add this compute
         ./openvim host-add host.yaml

         
  **Note**: it must be noted that Openmano, and particularly openvimd module, has been tested with servers based on Xeon E5 Intel processors with Ivy Bridge architecture. No tests have been carried out with Intel Core i3, i5 and i7 families, so there are no guarantees that the integration will be seamless.

##Adding external networks##

- Let's list the external networks:

         ./openvim net-list

- Let's create some external networks in openvim. These networks are public and can be used by any VNF. It must be noticed that these networks must be pre-provisioned in the compute nodes in order to be effectively used by the VNFs. The pre-provision will be skipped since we are in test mode. Four networks will be created:
    - **default** -> default NAT network provided by libvirt. By creating this network, VMs will be able to connect to default network in the same host where they are deployed.
    - **macvtap:em1** -> macvtap network associated to interface "em1". By creating this network, we allow VMs to connect to a macvtap interface of physical interface "em1" in the same host where they are deployed. If the interface naming scheme is different, use the appropriate name instead of "em1".
    - **bridge_net** -> bridged network intended for VM-to-VM communication. The pre-provision of a Linux bridge in all compute nodes is described in [[Compute node configuration#pre-provision-of-linux-bridges]]. By creating this network, VMs will be able to connect to the Linux bridge "virbrMan1" in the same host where they are deployed. In that way, two VMs connected to "virbrMan1", no matter the host, will be able to talk each other.
    - **data_net** -> external data network intended for VM-to-VM communication. The pre-provision of this network in the external switch is described in [[NFV datacenter]]. By creating this network, VMs will be able to connect to a network element connected behind a physical port in the external switch.

    In order to create external networks, use 'openvim net-create', specifying a file with the network information. Now we will create the 4 networks:

         ./openvim net-create test/networks/net-example0.yaml
         ./openvim net-create test/networks/net-example1.yaml
         ./openvim net-create test/networks/net-example2.yaml
         ./openvim net-create test/networks/net-example3.yaml

- Let's list the external networks:

         ./openvim net-list
         2c386a58-e2b5-11e4-a3c9-52540032c4fa   data_net
         35671f9e-e2b4-11e4-a3c9-52540032c4fa   default
         79769aa2-e2b4-11e4-a3c9-52540032c4fa   macvtap:em1
         8f597eb6-e2b4-11e4-a3c9-52540032c4fa   bridge_net

  You can build your own networks using the template 'templates/network.yaml'. Alternatively, you can use 'openvim net-create' without a file and answer the questions:

      ./openvim net-create

  You can delete a network, e.g. "macvtap:em1", using the command:

      ./openvim net-delete macvtap:em1

##Creating a new tenant##
- Now let's create a new tenant "admin":

        $ openvim tenant-create
        tenant name? admin
        tenant description (admin)?
        <uuid>   admin   Created

- Take the uuid of the tenant and update the environment variables used by openvim client:

        export OPENVIM_TENANT=<obtained uuid>
        #echo "export OPENVIM_TENANT=<obtained uuid>" >> /home/${USER}/.bashrc
        openvim config                             #show openvim env variables

