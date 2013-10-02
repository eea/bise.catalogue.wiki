BISE Catalogue is intended to run on Linux/Unix-based operating systems. It has been used and tested on Ubuntu Server 12.04 and Mac OSX 10.8.

Be sure that you have this software and libraries installed on the server before launching a deployment tasks. These must be globally installed by the server administrator.

# Initial steps

```
# apt-get -y install curl git-core python-software-properties
```

# Nginx
```
# add-apt-repository ppa:nginx/stable
# apt-get update
# apt-get -y install nginx
# service nginx start
```

# PostgreSQL

```
# add-apt-repository ppa:pitti/postgresql
# apt-get update
# apt-get install postgresql libpq-dev
# sudo -u postgres psql
```

```
postgres=# \password
Enter new password: 
Enter it again:
```

Create a user with its password:
```
postgres=# create user catalogue with password '****';
CREATE ROLE
```

# NODEJS for Asset pipeline

```
# add-apt-repository ppa:chris-lea/node.js
# apt-get update
# apt-get -y install nodejs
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

# RVM or RBENV

...

# Ruby 1.9.3

...





# ElasticSearch


...