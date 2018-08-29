# Cowboy Install

## set up AWS

create VPC, instance, ELB

## Set up config with Amazon Parameter Store

https://console.aws.amazon.com/systems-manager/parameters/

## install code

```
# SSH into machine
git clone https://github.com/kinfoundation/marketplace-server.git /opt/marketplace-server

# install node
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs

# install deps
sudo apt install -y build-essential python-pip jq
pip install -U pip
pip install awscli --upgrade --user

# install DD agent
DD_API_KEY=<API_KEY> bash -c "$(curl -L https://raw.githubusercontent.com/DataDog/datadog-agent/master/cmd/agent/install_script.sh)"

# install npm deps
npm i

# build the server
npm run build

# get configuration (from aws ssm) and parse with jq:
# parameters are stored as json in aws ssm parameter store under a single encrypted parameter
# we parse the json and set the all the config files to the same value
aws --region=us-east-1 ssm get-parameters --names prod-marketplace --with-decryption | jq '.Parameters[] | select(.Name == "prod-marketplace") | .Value | fromjson' | tee /opt/marketplace-server/config/* > /dev/null

# on the marketplace-internal machines run the following:
# Get the public/ private JWT encryption keys from SSM
## for public
/opt/marketplace-server/operational/get_keys.sh
## for private
/opt/marketplace-server/operational/get_keys.sh private

```

## install nginx

`apt update && apt install -y nginx`

paste the following to `/etc/nginx/sites-enabled/default`
```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    server_name api.kinmarketplace.com;

    resolver 8.8.8.8 8.8.4.4 valid=180s;

    location /index.html {
        return 444;
    }

    location / {
        proxy_pass http://localhost:3000;

        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_buffering off;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $host:$server_port;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

paste the following into `/etc/systemd/system/marketplace.service`:
```
[Unit]
Description=Run marketplace-server
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/opt/marketplace-server
ExecStart=/usr/bin/npm run start  # for internal it's start-internal
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

give permissions to systemd
```
chown ubuntu:www-data /opt/marketplace-server -R
```

start the service
```
systemctl enable marketplace.service
systemctl start marketplace.service
```

## Test your work

* view logs with `journalctl -u marketplace.service`
* check endpoint `curl localhost/status`


# Configure DataDog Agent
`/etc/datadog-agent/datadog.yaml`:

```
# Set the host's tags (optional)
tags:
  - mytag
  - env:prod
  - role:database
```