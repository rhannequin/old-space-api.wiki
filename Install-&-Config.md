## Installation

You must have [Ruby](https://www.ruby-lang.org/fr/documentation/installation/) installed. Version `2.2.3` could be a good start.

The `bundler` gem is recommended: `$ gem install bundler`.

Then, you can download the project and install it:

    $ git clone https://github.com/rhannequin/space-api.git
    $ cd space-api
    $ bundle install

## Config file

First, you must create your own `config/application.yml` file from `config/application.example.yml` because it is not versioned.

You will find in this file several keys to fill like the proxy settings if you need it (`PROXY_USE`, `PROXY_HOST`, ...).


## Database setup

Create your database and run the migrations with:

    $ bundle exec rake db:create
    $ bundle exec rake db:migrate

Then, you have to fill your database with static data:

    $ bundle exec rake parser:all