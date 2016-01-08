The following guide supposes that you want to install the application to Red Hat Enterprise Server 6.6, but the approach is similar for other systems as well.
Other assumtions:
* the application will be accessed using the following domain: metadatacenter.net
* the IP of the server is 71.67.213.120

# Set up hostnames
If you have access to your DNS, then define three A records:
* cedar.metadatacenter.net
* data.metadatacenter.net
* repo.metadatacenter.net
pointing to the same IP: 71.67.213.120

If you do not have access to the DNS, just add the above hostnames to your client hosts file, pointing to the same IP. 

Optional step:
On the server add the above hostnames pointing to 127.0.0.1 to the hosts file
    vi /etc/hosts

# Install MongoDB
The steps are defined in the following guide:
https://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/
The short version is as follows:
Add yum repo for mongodb:

    vi /etc/yum.repos.d/mongodb-org-3.2.repo

Paste the following into the file:

    [mongodb-org-3.2]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.2/x86_64/
    gpgcheck=0
    enabled=1

Then you install mongod:

    sudo yum install -y mongodb-org

The installation will enable the service to be automatically restarted when the server reboots. However if you want to start or stop it by hand, you can use the service command

    sudo chkconfig mongod on

    service mongod start
    service mongod stop

# Install NginX
Install NginX based on the documentation found on their site:

https://www.nginx.com/resources/wiki/start/topics/tutorials/install/

Important Notice: Not every step was working for us, so you can follow our steps below.

Add yum repo for mongodb:

    /etc/yum.repos.d/nginx.repo

Paste the following lines into the file

    [nginx]
    name=nginx repo
    baseurl=http://nginx.org/packages/rhel/6/$basearch/
    gpgcheck=0
    enabled=1

Check if yum sees the correct version of nginx

    yum list | grep nginx
    yum info nginx
    yum search nginx

Install nginx

    yum install nginx

Add the service

   sudo chkconfig nginx on

Start the service

   service nginx start
    

# Install Git

# Install Java

# Install maven

# Checkout the components