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

Exit from the postgres user environment

```
exit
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


# RBENV
After creating a user, login to machine with deployer user and install rbenv.
```
curl -L https://raw.github.com/fesplugas/rbenv-installer/master/bin/rbenv-installer | bash
```
Edit .profile file and add the following lines:
```
export RBENV_ROOT="${HOME}/.rbenv"
if [ -d "${RBENV_ROOT}" ]; then
  export PATH="${RBENV_ROOT}/bin:$PATH"
  eval "$(rbenv init)"
fi
```
Load .profile file
```
source .profile
```
And bootstrap rbenv with this way:
```
rbenv bootstrap-ubuntu-12-04
```
Install Ruby 1.9.3-p448
```
rbenv install 1.9.3-p448
rbenv global 1.9.3-p448
```
To ensure Ruby is installed correctly, run this command:
```
ruby -v
ruby 1.9.3p448 (2013-06-27 revision 41675) [x86_64-linux]
```

# Bundler
```
gem install bundler --no-ri --no-rdoc
```

# ElasticSearch
Install Java runtime environment
```
sudo apt-get install openjdk-7-jre-headless -y
```

The search engine should be setup in a separated server. Change XX and Y with its version.
```
wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.XX.Y.deb
sudo dpkg -i elasticsearch-0.XX.Y.deb
```
And setup the elasticsearch following the steps provided in [ElasticSearch Documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-configuration.html) editing the file in:
```
/etc/elasticsearch/elasticsearch.yml
```

Example config file for a single elasticsearch cluster:
```
cluster.name: "Catalogue Cluster"
node.name: "Catalogue Master Node"
node.master: true
index.number_of_shards: 5
index.number_of_replicas: 1
path.conf = /etc/elasticsearch
transport.tcp.compress: true
http.max_content_length: 100
```
Start the server:
```
sudo service elasticsearch start
```
To ensure elasticsearch is working fine, you can launch this command and it should return a JSON if a elastic search is up and running:
```
curl http://localhost:9200
```

# Next steps
After installing all the prerequisites, follow the steps to deploy on this server:
[Production Setup Guide](https://github.com/eea/bise.catalogue/wiki/Production-setup-guide)