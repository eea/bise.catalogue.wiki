BISE Catalogue is intended to run on Linux/Unix-based operating systems. It has been used and tested on CentOS 6.5.4 and Mac OSX.

Be sure that you have this software and libraries installed on the server before launching a deployment tasks. These must be globally installed by the server administrator.

# Initial steps
```
# yum install curl git-core python-software-properties libsqlite3-dev
```

# Nginx
```
# wget http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm
# rpm -ivh nginx-release-centos-6-0.el6.ngx.noarch.rpm
# yum install nginx
# /etc/init.d/nginx start
```

### Turn on nginx service
```
# chkconfig nginx on
```

# PostgreSQL
```
# yum install postgresql postgresql-server postgresql-devel
# service postgresql initdb
# service postgresql start
```

Set a password for the postgres user:
```
# su - postgres
$ psql
postgres=# \password
postgres=# \q
```
And set password twice.

Exit from the postgres user environment
```
exit
```

# NodeJS for Asset pipeline
```
yum -y groupinstall "Development Tools"
cd /usr/src
wget http://nodejs.org/dist/v0.10.28/node-v0.10.28.tar.gz
tar zxf node-v0.10.28.tar.gz
cd node-v0.10.28
./configure
make
make install
```

# Add a deployer user
```
# adduser deployer -g adm
Adding user `deployer' ...
Adding new user `deployer' (1000) with group `adm' ...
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
Edit .bash_profile file and add the following lines:
```
export PATH="/home/deployer/.rbenv/bin:$PATH"
eval "$(rbenv init -)"
```
Load .bash_profile file
```
source .bash_profile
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
Add the following lines to the /etc/elasticsearch/elasticsearch.yml file:
```
cluster.name: "Catalogue Cluster"
node.name: "Catalogue Master Node"
node.master: true
index.number_of_shards: 5
index.number_of_replicas: 1
path.conf: /etc/elasticsearch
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