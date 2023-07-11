## Edit firewall rules
```bash
sudo vim /etc/iptables/rules.v4
```

Add after port 22
```bash
-A INPUT -p tcp -m state --state NEW -m tcp --dport 80 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 443 -j ACCEPT
```

Reload iptables
```bash
sudo iptables-restore < /etc/iptables/rules.v4
sudo iptables -S
```

## Setup everything else
```bash
sudo docker build -f docker/Dockerfile-aarch64 . -tatfal-ai

# For troubleshooting:
# sudo docker run --rm -it -v /dev/shm:/dev/shm --entrypoint /bin/bash atfal-ai:latest

# Test that it runs
sudo docker run --rm -it -v /dev/shm:/dev/shm atfal-ai:latest

## Create service
cat <<EOF | sudo tee /etc/systemd/system/atfal-ai.service
[Unit]
Description=Fast API
After=docker.service
Requires=docker.service
ReloadPropagatedFrom=docker.service

[Service]
TimeoutStartSec=0
Restart=always
ExecStartPre=-/usr/bin/docker exec %n stop
ExecStartPre=-/usr/bin/docker rm %n
ExecStart=/usr/bin/docker run --rm --name %n \
            -p 8080:8080 \
            --shm-size=4g \
            atfal-ai:latest
ExecStop=-/usr/bin/docker kill %n

[Install]
WantedBy=default.target
EOF

sudo systemctl enable atfal-ai

# Service troubleshooting
# journalctl -xeu atfal-ai.service

sudo DEBIAN_FRONTEND=noninteractive apt install -y nginx certbot python3-certbot-nginx

sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/api
sudo rm -f /etc/nginx/sites-enabled/default
(cd /etc/nginx/sites-enabled/ && sudo ln -s ../sites-available/api)

sudo systemctl restart nginx
sudo systemctl enable nginx

sudo certbot --nginx  -d ai.atfalmafkoda.net --agree-tos --non-interactive -m webmaster@atfalmafkoda.net

# nginx block exploits snippet
cat <<EOF | sudo tee /etc/nginx/snippets/common-exploits.conf
    ## From: https://www.howtoforge.com/nginx-how-to-block-exploits-sql-injections-file-injections-spam-user-agents-etc
    ## Block SQL injections
    set \$block_sql_injections 0;
    if (\$query_string ~ "union.*select.*\(") {
        set \$block_sql_injections 1;
    }
    if (\$query_string ~ "union.*all.*select.*") {
        set \$block_sql_injections 1;
    }
    if (\$query_string ~ "concat.*\(") {
        set \$block_sql_injections 1;
    }
    if (\$block_sql_injections = 1) {
        return 403;
    }

    ## Block file injections
    set \$block_file_injections 0;
    if (\$query_string ~ "[a-zA-Z0-9_]=http://") {
        set \$block_file_injections 1;
    }
    if (\$query_string ~ "[a-zA-Z0-9_]=(\.\.//?)+") {
        set \$block_file_injections 1;
    }
    if (\$query_string ~ "[a-zA-Z0-9_]=/([a-z0-9_.]//?)+") {
        set \$block_file_injections 1;
    }
    if (\$block_file_injections = 1) {
        return 403;
    }

    ## Block common exploits
    set \$block_common_exploits 0;
    if (\$query_string ~ "(<|%3C).*script.*(>|%3E)") {
        set \$block_common_exploits 1;
    }
    if (\$query_string ~ "GLOBALS(=|\[|\%[0-9A-Z]{0,2})") {
        set \$block_common_exploits 1;
    }
    if (\$query_string ~ "_REQUEST(=|\[|\%[0-9A-Z]{0,2})") {
        set \$block_common_exploits 1;
    }
    if (\$query_string ~ "proc/self/environ") {
        set \$block_common_exploits 1;
    }
    if (\$query_string ~ "mosConfig_[a-zA-Z_]{1,21}(=|\%3D)") {
        set \$block_common_exploits 1;
    }
    if (\$query_string ~ "base64_(en|de)code\(.*\)") {
        set \$block_common_exploits 1;
    }
    if (\$block_common_exploits = 1) {
        return 403;
    }

    ## Block spam
    set \$block_spam 0;
    if (\$query_string ~ "\b(ultram|unicauca|valium|viagra|vicodin|xanax|ypxaieo)\b") {
        set \$block_spam 1;
    }
    if (\$query_string ~ "\b(erections|hoodia|huronriveracres|impotence|levitra|libido)\b") {
        set \$block_spam 1;
    }
    if (\$query_string ~ "\b(ambien|blue\spill|cialis|cocaine|ejaculation|erectile)\b") {
        set \$block_spam 1;
    }
    if (\$query_string ~ "\b(lipitor|phentermin|pro[sz]ac|sandyauer|tramadol|troyhamby)\b") {
        set \$block_spam 1;
    }
    if (\$block_spam = 1) {
        return 403;
    }

    ## Block user agents
    set \$block_user_agents 0;

    # Don't disable wget if you need it to run cron jobs!
    #if (\$http_user_agent ~ "Wget") {
    #    set \$block_user_agents 1;
    #}

    # Disable Akeeba Remote Control 2.5 and earlier
    if (\$http_user_agent ~ "Indy Library") {
        set \$block_user_agents 1;
    }

    # Common bandwidth hoggers and hacking tools.
    if (\$http_user_agent ~ "libwww-perl") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "GetRight") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "GetWeb!") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "Go!Zilla") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "Download Demon") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "Go-Ahead-Got-It") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "TurnitinBot") {
        set \$block_user_agents 1;
    }
    if (\$http_user_agent ~ "GrabNet") {
        set \$block_user_agents 1;
    }

    if (\$block_user_agents = 1) {
        return 403;
    }
EOF

# nginx site
cat <<EOF | sudo tee /etc/nginx/sites-available/api
upstream app_server {
    zone app_server 32k;
    least_conn;
    server 127.0.0.1:8080 max_fails=2 fail_timeout=10s max_conns=4;
    keepalive 1024;
}
server {
    listen 80 default_server;
    server_name ai.atfalmafkoda.net;
    return 301 https://ai.atfalmafkoda.net$request_uri;
}
server {
    server_name ai.atfalmafkoda.net;

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/ai.atfalmafkoda.net/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/ai.atfalmafkoda.net/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

    location = /favicon.ico { access_log off; log_not_found off; }

    location / {
        include proxy_params;
        proxy_pass http://app_server;
    }
}
EOF

sudo service nginx restart

# Test it
curl https://ai.atfalmafkoda.net/docs -I


```