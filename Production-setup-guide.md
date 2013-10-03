Once followed all the steps described in prerequisites, project can be deploy with an automated task.
### Clone the project
```
git clone git@github.com:eea/bise.catalogue.git
cd bise.catalogue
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
```
cap deploy:setup
```
Set database connection creating a file in: /home/deployer/apps/catalogue/shared/config/database.yml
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
After setting up database connection, deploy from project path:
```
cap deploy:cold
```
** on deploy:setup will break due to you must copy this file and edit it:
```
cp /home/deployer/apps/catalogue/shared/config/database.example.yml /home/deployer/apps/catalogue/shared/config/database.yml
```

### Next deployments
This automated task will deploy the latest commit from the branch specified in "config/deploy.rb" file.
```
cap deploy
```
