BISE Catalogue is intended to run on Linux/Unix-based operating systems. It has been used and tested on Ubuntu Server 12.04 and Mac OSX 10.8.

Be sure that you have this software and libraries installed on the server before launching a deployment tasks. These must be globally installed by the server administrator.

# Initial steps
```
sudo apt-get -y install curl git-core python-software-properties
```
# Nginx
```
sudo add-apt-repository ppa:nginx/stable
sudo apt-get update
sudo apt-get -y install nginx
sudo service nginx start
```
# PostgreSQL
```
sudo add-apt-repository ppa:pitti/postgresql
sudo apt-get update
sudo apt-get install postgresql libpq-dev
```
Set a password for the postgres user:
```
sudo -u postgres psql
postgres=# \password
Enter new password: 
Enter it again:
```
# NodeJS for Asset pipeline
```
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get -y install nodejs
```
# Add a deployer user
```
# adduser deployer --ingroup admin
Adding user `deployer' ...
Adding new user `deployer' (1000) with group `admin' ...
Creating home directory `/home/deployer' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for deployer
Enter the new value, or press ENTER for the default
        Full Name []: 
        Room Number []: 
        Work Phone []: 
        Home Phone []: 
        Other []: 
Is the information correct? [Y/n] Y
```
Add user to sudoers if needed:
```
sudo adduser deployer sudo
```


# RVM or RBENV
After creating a user, login to the maching with deployer user and install rbenv or rvm.
```
\curl -L https://get.rvm.io | bash -s stable
```
# Ruby
Install Ruby 1.9.3-p448
```
rvm install 1.9.3-p448
rvm user 1.9.3-p448
```
# Bundler
```
gem install bundler --no-ri --no-rdoc
rbenv rehash
```
# Setup GitHub credentials
```
ssh git@github.com
The authenticity of host 'github.com (207.97.227.239)' can't be established.
RSA key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,207.97.227.239' (RSA) to the list of known hosts.
Permission denied (publickey).
```

# ElasticSearch
The search engine should be setup in a separated server. Change XX and Y with its version.
```
wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.XX.Y.deb
sudo dpkg -i elasticsearch-0.XX.Y.deb
```
And setup the elasticsearch node editing the file in:
```
/etc/elasticsearch/elasticsearch.yml
```