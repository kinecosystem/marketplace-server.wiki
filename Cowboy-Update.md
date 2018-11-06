# Updating Manually

For both marketplace-public and marketplace-internal:

* SSH to machine
* cd to where code is `cd /opt/marketplace-server`
* `git status` take note of the commit in case of a rollback
* git pull
* `npm i`
* `make build`
* `aws --region=us-east-1 ssm get-parameters --names prod-marketplace --with-decryption | jq '.Parameters[] | select(.Name == "prod-marketplace") | .Value | fromjson' | tee /opt/marketplace-server/config/* > /dev/null`
* `sudo systemctl restart marketplace.service`

Check your work with `curl localhost/status` for example

* Remember to update both `marketplace-public` and `marketplace-internal`