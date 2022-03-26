
# 1. Classic 

```
doas gem install rails
rails new tutorial_rwrt --skip-javascript --skip-hotwire --skip-asset-pipeline --skip-action-text --skip-action-mailbox --skip-action-mailer --database=postgresql
cd tutorial_rwrt


```
Create .env

gem 'dotenv-rails'

Change config/database.yml

Create database

bin/rails g scaffold comment author:string comment:text 

config.hosts << "my.domain.tld"

in config/application.rbk if needed

bin/rails s -p 5300 -b 192.168.7.4

Open http://nuevo.nocheyniebla.org:4300/comments/


