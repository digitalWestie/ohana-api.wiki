# How to install and deploy Ohana on Centos 6.0

## Install Prerequisites

Before you can run Ohana API, you'll need to have the following software packages installed on your computer: Git, RVM, Ruby 2.1+, and [Postgres][postgres]. If you're on a Linux machine, you'll also need [Node.js][node] and libpq-dev.

[ruby]: https://github.com/codeforamerica/howto/blob/master/Ruby.md
[postgres]: https://github.com/codeforamerica/howto/blob/master/PostgreSQL.md
[node]: https://github.com/codeforamerica/howto/blob/master/Node.js.md

### Prerequisites: Installing [RVM and Ruby][ruby]

Visit http://rvm.io and download gpg then curl latest rvm (don't download rails with it).
Follow set up instructions which should suggest: 
  
  Adding user admin to group rvm (usermod -G rvm admin).
  run source /etc/profile.d....
  logout and login

Installing Ruby version 2.1.2 using rvm: `rvm install ruby-2.1.2`

Test this by calling `which ruby`

Other useful RVM commands:

  `rvm list` - shows available versions
  `rvm use ruby-x.x.x` - to switch versions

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