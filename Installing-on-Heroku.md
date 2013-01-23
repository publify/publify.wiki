In order to install Typo on Heroku, you'll need to do some minor tweaks...

## Gemfile

Heroku does not seem to like custom Ruby in the top of the Gemfile. Remove all the custom Ruby code at the top of the Gemfile to detect the database adapter and just add gem "pg" after the gem rails (of course you'll add at least one PostgreSQL plugin to your Heroku instance).
Heroku also needs the ruby to be declared, add `ruby "1.9.3"` after the source.
Heroku will also boot your app on Webrick, the default Ruby web server, which is rather slow. Just add thin to get some free speed.

The Gemfile should look like this:

    source :rubygems

    ruby '1.9.3'

    gem 'rails', '~> 3.2.11'
    gem 'thin'
    gem 'pg'
    # ...

`bundle install` after the change.

## Gemfile.lock

Heroku needs Gemfile.lock to be in the Git repository. Remove Gemfile.lock from .gitignore and add it `git add .gitignore Gemfile.lock`

## Assets precompile

Add `config.assets.initialize_on_precompile = false` to config/application.rb.
