# Welcome to the agent-panel wiki!

## HOWTO : Set up on local machine and kick-ass!
***


* Clone repo and deploy at, say 'local-agent.magictiger.com' 
* Create a static route to localhost.
* Login to the staging agent panel with a set of valid staging login credentials.
* Get an android app pointing to staging environment and start communicating.

Here's a sample nginx conf for the local nginx.

```
server {

        listen 80;
        access_log  /usr/local/etc/nginx/logs/agent.magictiger.access.log;
        #error_log   /var/log/nginx/error.log info;
        error_log   /usr/local/etc/nginx/logs/agent.magictiger.error.log error;

        server_name local-agent.magictiger.com;


        location /api/messaging/ {
                proxy_pass http://dev-api.magictiger.com/messaging/;
                proxy_set_header Host dev-api.magictiger.com;
        }

        location /api/ {
                proxy_pass http://dev-api.magictiger.com/;
                proxy_set_header Host dev-api.magictiger.com;
        }


        location /http-bind/ {
                proxy_pass http://dev-agent.magictiger.com/http-bind/;
                proxy_set_header Host dev-agent.magictiger.com;
                proxy_buffering off;
                tcp_nodelay on;
        }

        location / {
                root <CLONE_DIR>/;
                index index.html;
        }
}
```