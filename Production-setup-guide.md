Once followed all the steps described in prerequisites, project can be deploy with an automated task.
### Clone the project
Download the sourcecode from GitHub in your local machine:
```
git clone git@github.com:eea/bise.catalogue.git
cd bise.catalogue
```
### Database setup
Set database connection creating a file in: /home/deployer/apps/catalogue/shared/config/database.yml
```
cp /home/deployer/apps/catalogue/shared/config/database.example.yml /home/deployer/apps/catalogue/shared/config/database.yml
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
Set search engine connection duplicating the example file
```
cp /home/deployer/apps/catalogue/shared/config/elasticsearch.example.yml /home/deployer/apps/catalogue/shared/config/elasticsearch.yml
```

### Environment Variables
In order to check LDAP roles is necessary to duplicate default.env file and add Eionet LDAP admin user and pass on it.
```
EIONET_USER: default_user
EIONET_PASS: default_pass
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