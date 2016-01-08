The following guide supposes that you want to install the application on Red Hat Enterprise Server 6.6, but the approach is similar for other systems as well.
Other assumptions:
* the application will be accessed using the following domain: _metadatacenter.net_
* the IP of the server is _71.67.213.120_
* MongoDB version: _3.2.0_
* NginX version: _1.8.0_
* Java version:
* Maven version:
* Git version:

[[Set up hostnames|Set up hostnames]]

[[Install MongoDB|Install MongoDB]]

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