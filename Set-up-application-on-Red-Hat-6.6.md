## Introduction
The following guide assumes that you will install the application on Red Hat Enterprise Server 6.6, but the approach is similar for other systems as well.
Other assumptions:
* the commands are executed with a dedicated user, _cedar_user_, who has sudo privileges.
* **nothing should be installed with root unless explicitly specified so!**
* the application will be accessed using the following domain: _metadatacenter.net_
* the IP of the server is _71.67.213.120_
* MongoDB version: _3.2.0_
* NginX version: _1.8.0_
* Java version: _1.8.0.65_
* Maven version: _3.3.3_
* Git version: _1.7.1_

## Contents
1. [[Set up hostnames|Set up hostnames]]
1. [[Install MongoDB|Install MongoDB]]
1. [[Install NginX|Install NginX]]
1. [[Configure NginX|Configure NginX]]
1. [[Install Git|Install Git]]
1. [[Install Maven|Install Maven]]
1. [[Install Java|Install Java]]
1. [[Download the components|Download the components]]
1. [[Setup NodeJS, NPM, Gulp|Setup NodeJS, NPM, Gulp]]
1. [[Configure and launch the front end|Configure and launch the front end]]
1. [[Configure and launch the back end|Configure and launch the back end]]