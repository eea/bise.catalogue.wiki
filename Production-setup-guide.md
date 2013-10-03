Once followed all the steps described in prerequisites, project can be deploy with an automated task.

### Clone the project
```
git clone git@github.com:eea/bise.catalogue.git
cd bise.catalogue
```
### Database connection
Copy file in "config/database.example.yml" to "config/database.yml" and edit production parameters:
```
production:
  adapter: postgresql
  encoding: unicode
  database: catalogue_production
  pool: 5
  host: 192.168.1.10
  username: postgres
  password: ********
```

### Deployment options
Edit file in config/deploy.rb" and change the following lines with values of the server.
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
cap deploy:cold
```

### Next deployments
This automated task will deploy the latest commit from the branch specified in "config/deploy.rb" file.
```
cap deploy
```
