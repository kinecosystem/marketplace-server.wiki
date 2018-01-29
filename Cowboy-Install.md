SSH into machine

git clone https://github.com/kinfoundation/marketplace-server.git /opt/marketplace-server
apt update -y
apt install -y nginx
# install node
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
# install npm deps
npm i
# run the server
npm run restart