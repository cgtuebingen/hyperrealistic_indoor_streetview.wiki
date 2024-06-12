# Installing HISV on a publicly accessible server

(This was tested using Ubuntu 22.04)

```
sudo apt update

#install node
sudo apt install nodejs
# check if installation was successful 
node -v
# installing npm
sudo apt install npm

#installing yarn
npm install --global yarn

# check if installation was successful 
yarn --version

# get latest version of repo
git clone git@github.com:cgtuebingen/hyperrealistic_indoor_streetview.git

cd hyperrealistic_indoor_streetview

# this will start the server, by default using port 3000
yarn build && yarn start
```