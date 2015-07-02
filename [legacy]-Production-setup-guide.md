Once followed all the steps described in prerequisites, project can be deploy with an automated task.

First of all, we need to install also in the local machine the same version or ruby installed in the deployment server. We will follow the following steps:

Install `rbenv`:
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

Install `gem`:

```
cd /tmp
wget http://production.cf.rubygems.org/rubygems/rubygems-2.1.5.tgz
tar xzf rubygems-2.1.5.tgz
cd rubygems-2.1.5
ruby setup.rb
```

#### Actual pre-setup:

Install `bundler`:

```
gem install bundler
```

Do some setup for capybara:
```
sudo yum install epel-release
sudo yum install qtwebkit-devel
sudo ln -s /usr/lib64/qt4/bin/qmake /usr/bin/qmake
```

### Clone the project
Download the sourcecode from GitHub in your local machine:
```
git clone git@github.com:eea/bise.catalogue.git
cd bise.catalogue
```

Install the dependencies:

```
rbenv exec bundle install
```


### Database setup
Set database connection creating a file in: bise.catalogue/config/database.yml
```
cp config/database.example.yml config/database.yml
```
Edit production details:
```
production:
  adapter: postgresql
  encoding: unicode
  database: catalogue_production
  pool: 5
  host: localhost
  username: postgres
  password: ********
```

### ElasticSearch setup
Set search engine connection editing file at path:
```
config/elasticsearch.yml
```

### LDAP setup
To setup ldap connection is necessary to duplicate default.env as Dotenv.env file and add Eionet LDAP admin user and pass on it.
```
EIONET_USER: default_user
EIONET_PASS: default_pass
```

Also, ldap.yml file must be created from ldap.default.yml:
```
cp config/ldap.default.yml config/ldap.yml
```
An edit the admin user details in production environment:
```
production:
  host: ldap.eionet.europa.eu
  port: 389
  attribute: uid
  base: ou=Users,o=EIONET,l=Europe
  admin_user: uid=arriejon,ou=Users,o=EIONET,l=Europe
  admin_password: <<PASSWORD>>
  ssl: false
  <<: *AUTHORIZATIONS
```

### Deployment options
Edit file in config/deploy.rb" and change the following lines with server's values:
```
set :user, "deployer"
set :password, "********"

role :web, "89.0.1.129"                          # Your HTTP server, Apache/etc
role :app, "89.0.1.129"                          # This may be the same as your `Web` server
role :db,  "89.0.1.129", :primary => true        # This is where Rails migrations will run
role :db,  "89.0.1.129"
```
### First deployment
Set up deployment configurations and create release folders
```
cap deploy:setup
```
** on deploy:setup can break if you don't create database.yml.
```
cap deploy:cold
```



### Next deployments
This automated task will deploy the latest commit from the branch specified in "config/deploy.rb" file.
```
cap deploy
```

### Delete Nginx default enabled site:
In the server:
```
rm -rfv /etc/nginx/sites-enabled/default
```

Restart Nginx and Unicorn
```
sudo service unicorn_catalogue restart
sudo service nginx restart
```