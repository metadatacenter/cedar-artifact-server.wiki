The following guide supposes that you want to install the application to Red Hat Enterprise Server 6.6, but the approach is similar for other systems as well.
Other assumtions:
* the application will be accessed using the following domain: metadatacenter.org
* the IP of the server is 192.168.0.1

# Set up hostnames
If you have access to your DNS, then define three aliases for your IP:
* cedar.metadatacenter.org
* data.metadatacenter.org
* repo.metadatacenter.org

If you do not have access to the DNS, just add the above hostnames to your client hosts file, pointing to the right IP. Also on the server add the same hostnames pointing to 127.0.0.1
    vi /etc/hosts

# Install MongoDB
    yum install mongo

# Install NginX

# Install Git

# Install Java

# Install maven

# Checkout the components