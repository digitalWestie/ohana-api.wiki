# How to install and deploy Ohana on Centos 6

This guide covers environment set-up, installing, and deploying Ohana API on CentOS 6 using Apache 2 and Passenger.

## Install Prerequisites

Before you can run Ohana API, you'll need to have the following software packages installed on your computer: Git, RVM, Ruby 2.1+, and [Postgres][postgres]. If you're on a Linux machine, you'll also need [Node.js][node] and libpq-dev.

[ruby]: https://github.com/codeforamerica/howto/blob/master/Ruby.md
[node]: https://github.com/codeforamerica/howto/blob/master/Node.js.md

For installing postgresql I recommend following [this](http://www.unixmen.com/postgresql-9-4-released-install-centos-7/) (for installing) and then this [guide](http://www.cyberciti.biz/faq/psql-fatal-ident-authentication-failed-for-user/) (for configuring authentication).

### Installing [RVM and Ruby][ruby]

Visit http://rvm.io and download gpg then curl latest rvm (don't download rails with it).

Follow set up instructions which should include: 
  
Adding all users that will use rvm to the rvm group. E.g. `usermod -G rvm admin` or `usermod -G rvm apache` then running `source /etc/profile.d/rvm.sh`.

Installing Ruby version 2.1.2 using rvm: `rvm install ruby-2.1.2`

Test this by calling `which ruby`.

Other useful RVM commands:

  `rvm list` - shows available versions
  `rvm use ruby-x.x.x` - to switch versions

## Installing Passenger 

See passenger guide section ['2.4. Installing or upgrading on Red Hat, Fedora, CentOS or ScientificLinux'](https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#_installing_or_upgrading_on_red_hat_fedora_centos_or_scientificlinux) for reference. 

Import gpg keys: `rpm --import http://passenger.stealthymonkeys.com/RPM-GPG-KEY-stealthymonkeys.asc`

Install package: `yum install http://passenger.stealthymonkeys.com/rhel/6/passenger-release.noarch.rpm`

The following can be skipped: `yum install mod_passenger`

Before proceeding, make sure ruby gems (package manager) is up to date: `gem update --system`

Install the passenger gem: `gem install passenger`

Run the Phusion Passenger installer: `passenger-install-apache2-module`

At the end of the installation process, you will be asked to copy and paste a configuration snippet (containing LoadModule, PassengerRoot, etc.) into your Apache configuration file. If you’re upgrading, then you already had a similar configuration snippet. Be sure to remove the old one before pasting the new one.

Copy and paste the load module text below existing text in `/etc/httpd/conf/httpd.conf` (best put this with the other LoadModule calls). You will also be given an example document root, paste this into httpd.conf too. Once this is done restart the server.

Verify that Phusion Passenger is installed and running by restarting your web server and running: `passenger-memory-stats`. You should see a list of processes with memory usage stats. 

### Testing a Hello World application with Passenger

Follow the guide covered in section ['3.1. Tutorial/example: writing and deploying a Hello World Rack application'](https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#_tutorial_example_writing_and_deploying_a_hello_world_rack_application) of the Phusion Passenger guide. 

Create an application folder (preferably in `/var/www/html`), within that, create folders app, public, and tmp folders, then paste helloworld code into config.ru under the application folder. 

Setup httpd.conf to point to the application/public folder e.g.:

    <VirtualHost *:80>
      ServerName www.rackexample.com
      DocumentRoot /webapps/rack_example/public
      ....

Make sure config.ru is executable, and app's public and parent directories are readable by Apache: `chown -R apache:apache test_app`

Finally, restart the server and test the example with your browser.

## Install Ohana

**Get the application from github**

Install git source control unless already installed: `yum install git`

Get a copy of the code: `git clone <repository location>` e.g. `git clone https://github.com/digitalWestie/ohana-api`

**Use Ruby version 2.1.2**

The Ohana application uses Ruby 2.1.2 to install this using rvm run: `rvm install ruby-2.1.2`, then to use it run: `rvm use ruby-2.1.2`.

**Install Ohana's required gems** 

To install the gems required by the application navigate to the application directory and run: `bundle install`. This will install the gems listed in the application's `Gemfile`. 

If you get the following error: 

`An error occurred while installing pg (0.17.1), and Bundler cannot continue.
Make sure that gem install pg -v '0.17.1' succeeds before bundling.`

You should install the following:

`sudo yum install postgresql-libs postgresql-devel`

**Configure environment variables**

Inside the config folder, you will find a file named application.example.yml. Copy its contents to a new file called application.yml, and read through the documentation. 

Inside the config folder, you will also find a file called settings.yml. In that file, there are many settings you can, and should, customize. Read through the documentation to learn how you can customize the app to suit your needs.

**Setup the Postgres database**

Create a postgres database user with the same username and password as found in `ohana-api/config/database.yml`. First, enter the postgres console: `su postgres` and `psql`. Once in the console create a user with: 

`CREATE ROLE <username> WITH CREATEDB LOGIN PASSWORD '<password>';` 

To create a database you can use the ruby migration scripts. Exit the postgres console and run: `rake db:create RAILS_ENV=production` (from the application's root directory). If you get an error about a JS runtime not being available e.g. `ExecJS::RuntimeUnavailable: Could not find a JavaScript runtime.` then try installing nodejs with: `yum install nodejs`.

To add the database tables run `rake db:migrate RAILS_ENV=production`. Running `rake db:migrate` or `rake db:create` on its own will by default create and migrate the database for the development environment. 

**Importing data from a postgres dump**

Alternatively, you can import data from a dump of an existing database. To do this create a database with no tables by becoming the postgres user then creating the database from the psql console: 

`su - postgres` 

`psql`

`CREATE DATABASE ohana_api_production WITH OWNER <username> ENCODING 'UTF8';`

Replace `<username>` with the user-name you have specified in `config/database.yml`. Once you've done this you can list your databases using `\l` from the psql console. 

To import a plain-text dump to this new database run: `psql -U <username> --password ohana_api_production < <dump filename>`, again replacing `<username>` with the user from the config. file and specifying the appropriate file name.

**Setup categories**

If you imported data as in the step above you can skip this step. 

From your application's root directory run `RAILS_ENV=production rake db:seed` to setup the default categories. This runs the script in `db/seeds.rb`.

**Add a super admin**

If you imported data as in the step above you can skip this step. 

To open the application console run: `RAILS_ENV=production rails c`

Replace following details with your credentials:

```ruby
  a = Admin.create! :name => 'my name',
                    :email => 'ohana@samaritanhouse.com',
                    :password => 'ohanatest',
                    :password_confirmation => 'ohanatest',
                    :super_admin => true
  a.confirm!
```
Once you are finished with the rails console type `exit` to quit the console.

**Make assets available in production** 

In a production environment Rails apps use the [Asset Pipeline](http://guides.rubyonrails.org/asset_pipeline.html) to compress and fingerprint image, JavaScript, and CSS assets. Therefore these assets need to be compiled before they are available to the application. 

To compile assets run: `RAILS_ENV=production rake assets:precompile`. If this process is interrupted or doesn't work try removing any existing files first by running: `rake assets:clobber`.

## Configure Apache

In your Apache configuration file (generally found in `/etc/httpd/conf/httpd.conf`) you will need to set the document root and server name e.g.
 
```
<VirtualHost *:80>
    ServerName ohana.clacksweb.org.uk
    DocumentRoot /var/www/html/ohana-api/public
    <Directory /var/www/html/ohana-api/public>
        Allow from all
        Options -MultiViews
        # Uncomment this if you're on Apache >= 2.4:
        #Require all granted
        PassengerRuby /usr/local/rvm/gems/ruby-2.1.2@ohana-api/wrappers/ruby
    </Directory>
</VirtualHost>
```
The ruby location `PassengerRuby`, can be found by navigating to the application directory and then running: 

`passenger-config --ruby-command`

If this is not available, try installing the passenger gem, so that the command can be made available: `gem install passenger`.

**Setup permissions**

Make sure the application's directories are readable by Apache:
`chown -R apache:apache ohana-api`

Once this is done restart the server and you should be able to visit the application from your browser. 
If there any issues you can check the logs, typically located in: `/var/log/httpd`.

To restart the application itself: `touch tmp/restart.txt`

## Optimising Requests

By default, the app uses the geocoder gem for geocoding postcodes, and uses Google's service for lookups. If you'd like to use a different lookup service supported by the geocoder gem, set it on line 2 of `config/initializers/geocoder.rb`. You can also cache geocoding requests to improve the app's performance. Read more about this on the wiki page, [Customizing the geocoding configuration](https://github.com/digitalWestie/ohana-api/wiki/Customizing-the-geocoding-configuration).