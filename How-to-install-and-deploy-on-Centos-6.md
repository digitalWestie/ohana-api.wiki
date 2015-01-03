# How to install and deploy Ohana on Centos 6.0

### Install gems

  bundle

### Setup database

Set-up postgres username and password (if any) in

  config/database.yml

Then to create databse:

  rake db:create

To add database tables:

  rake db:migrate

### Edit configuration files

You should have the following two files in /config:

  application.yml
  settings.yml

See example.application.yml and example.settings.yml for guidance

### Setup categories (from applicaiton root directory):

  rake db:seed

### Add a super user to start with. Open rails console:

  rails c

### Add a super admin

Replace following details with your preference:

  a = Admin.create! :name => 'my name',
                    :email => 'ohana@samaritanhouse.com',
                    :password => 'ohanatest',
                    :password_confirmation => 'ohanatest',
                    :super_admin => true
  a.confirm!

### Run application:

  rails s