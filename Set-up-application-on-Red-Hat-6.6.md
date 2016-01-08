The following guide supposes that you want to install the application on Red Hat Enterprise Server 6.6, but the approach is similar for other systems as well.
Other assumptions:
* the application will be accessed using the following domain: _metadatacenter.net_
* the IP of the server is _71.67.213.120_
* MongoDB version: _3.2.0_
* NginX version: _1.8.0_
* Java version:
* Maven version:
* Git version:


# Set up hostnames
If you have access to your DNS, define three A records:
* cedar.metadatacenter.net
* data.metadatacenter.net
* repo.metadatacenter.net

pointing to the same IP: 71.67.213.120

If you do not have access to the DNS, just add the above hostnames to your client machines hosts file, pointing to the same IP (Windows: C:\Windows\System32\drivers\etc\hosts, *nix: /etc/hosts)

    127.0.0.1   cedar.metadatacenter.net
    127.0.0.1   data.metadatacenter.net
    127.0.0.1   repo.metadatacenter.net

_Optional step:_

On the server add the above hostnames pointing to 127.0.0.1 to the hosts file

    vi /etc/hosts

    127.0.0.1   cedar.metadatacenter.net
    127.0.0.1   data.metadatacenter.net
    127.0.0.1   repo.metadatacenter.net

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

Then install mongod:

    sudo yum install -y mongodb-org

The installation will enable the service to be automatically started when the server reboots. If you want to be sure this is the case, add the service:

    sudo chkconfig mongod on

If you want to start or stop the service, you can use the service command:

    service mongod start
    service mongod stop

# Install NginX
Install NginX based on the documentation found on their site:

https://www.nginx.com/resources/wiki/start/topics/tutorials/install/

**Important Notice:**

Not every step was working for us, so you can follow our steps below.

Add yum repo for mongodb:

    /etc/yum.repos.d/nginx.repo

Paste the following lines into the file (this is where we did different thing then the official documentation, by explicitly specifying the release version):

    [nginx]
    name=nginx repo
    #baseurl=http://nginx.org/packages/rhel/$releasever/$basearch/
    baseurl=http://nginx.org/packages/rhel/6/$basearch/
    gpgcheck=0
    enabled=1

Check if yum sees the correct version of nginx using one of the below commands:

    yum list | grep nginx
    yum info nginx
    yum search nginx

Install nginx:

    yum install nginx

Add the service:

   sudo chkconfig nginx on

Start the service:

   service nginx start
    

# Install Git

# Install Java

# Install maven

# Checkout the components