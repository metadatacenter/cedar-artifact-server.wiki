###Install Node
Download NodeJS binary and install it:

    cd /usr/local
    wget https://nodejs.org/dist/v5.4.0/node-v5.4.0-linux-x64.tar.gz
    tar –xvf node-v5.4.0-linux-x64.tar.gz
    ln –s node-v5.4.0-linux-x64 node
    cd /usr/local/bin
    ln –s /usr/local/node/bin/node
    ln –s /usr/local/node/bin/nmp

After that:

cd /srv/cedar/cedar-template-editor/

sudo /usr/local/bin/npm install gulp

sudo /usr/local/bin/npm install bower

/srv/cedar/cedar-template-editor/node_modules/bower/bin/bower update
	1.3.16
	1.9.1