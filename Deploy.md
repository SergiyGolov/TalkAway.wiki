# Global
This webapp consist of a frontend developped using react and a backend made with django. Those two apps are completely separated from each other.

Has only one port was open on our server, we set the following config:
- / -> Front-end react
- /graphql -> Redirect on our graphql api based on django
- /ws -> Websockets redirect to a daphne front-server and managed by redis-server

# NGINX
Here is the nginx config we have used:

```
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

upstream uwsgi {
    server unix:/tmp/uwsgi.sock fail_timeout=0;
}

upstream daphne {
    server 127.0.0.1:8001 fail_timeout=0;
}

server {
    listen 80;
    server_name _;

    client_max_body_size 4G;

    root /var/www/TalkAway/current/app/djangochat/build;

    access_log /var/www/logs/access.log;
    error_log /var/www/logs/error.log;

    index index.html index.htm;

    location /{
        try_files $uri /index.html;
    }

    # WebSocket
    location ~ ^/ws {
	proxy_buffers 8 32k;
	proxy_buffer_size 64k;

        proxy_pass http://daphne
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
	proxy_set_header X-Real-IP $remote_addr;
	proxy_redirect off;

        #WebSocket proxy
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location ~ ^/graphql {
        try_files $uri @wsgi;
    }

    location @wsgi {
        uwsgi_pass uwsgi;
        include uwsgi_params;
    }
}
```

# React
To deploy our react app, we have juste clone the repository and compile our react project with `npm run build`. This command generate a `build` folder which contains the root of your compiled react app.

There is nothing more to do.

# Django channels - WebSockets
To be able set up websockets for django, we used daphne as the front door for connection et redi-server for managing the web-sockets.

The server daphne is running inside a service. The code of this service is the following (file : /etc/service/daphne/run)
```sh
#!/bin/sh
set -xe
cd /home/poweruser/www/TalkAway/current/api/djangochat
exec 2>&1
exec chpst -uwww-data /home/poweruser/www/TalkAway/shared/env/bin/daphne -p 8001 djangochat.asgi:application
```

Redi-server is also running inside a service ( file: /etc/service/redis/run)
```sh
#!/bin/sh
set -xe
exec 2>&1
exec chpst -uwww-data redis-server
```

## Service creation
Creating a service is pretty simple, you juste need to create a folder with the name of your service inside `/etc/service/` and then create a file named `run`. Warning, you need to make this file *executable* !

Once these steps done, you can use the following commands to manage your service:
```sh
sudo sv start service_name
sudo sv restart service_name
sudo sv reload service_name
sudo sv stop service_name
```