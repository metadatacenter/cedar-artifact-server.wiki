Backup the existing nginx configuration:

    sudo cp /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.backup

Edit the configuration file:

    sudo vi /etc/nginx/conf.d/default.conf

Add the below content before the existing _server_ block:

_Note: The below content is included in the **http** block if the main configuration file._

    proxy_buffering    off;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Scheme $scheme;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   Host $http_host;

    upstream cedar-frontend {
      server 127.0.0.1:4200;
    }

    upstream cedar-backend-data {
      server 127.0.0.1:9000;
    }

    upstream cedar-backend-repo {
      server 127.0.0.1:9001;
    }

    server {
      listen              80;
      server_name         cedar.metadatacenter.orgx;
      location / {
          proxy_pass http://cedar-frontend;
      }
    }

    server {
      listen              80;
      server_name         data.metadatacenter.orgx;
      location / {
          proxy_pass http://cedar-backend-data;
      }
    }

    server {
      listen              80;
      server_name         repo.metadatacenter.orgx;
      location / {
          proxy_pass http://cedar-backend-repo;
      }
    }

Restart nginx

    sudo service nginx restart