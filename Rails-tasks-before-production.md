## Needed for development

Add .ruby-version and .ruby-gemset files

Debugging
* Add byebug gem

Security
* Add brakeman gem
* Add bundler-audit gem

Testing
* Add rspec gems: 
  * rspec-rails
  * rspec_junit_formatter
  * capybararails-controller-testing
  * selenium-webdriver
  * webdrivers
* Add test coverage gems
  * coveralls
  * simplecov
  * simplecov-lcov
* add database_cleaner gem
* Create tests

Continuous Integration
* Set up CircleCI (.circleci/config.yml)

Code Linter
* Add rubocop gem and configure (.rubocop.yml & .rubocop_todo.yml)

Authentication
* Add devise gem and configure

## Needed for production mode

Variables for settings in dev/test/prod
* Add dotenv-rails gem (create .env.development, .env.test, and .env.production.local files as needed)

Database
* Add the mysql2 gem
* Set up config/database.yml to work with sqlite and mysql2 (depending on .env variables)

## Needed for deployment to servers

Deployment
* Add capistrano gems
  * capistrano, capistrano-bundler, capistrano-rails, capistrano-rvm
* rb-readline
ed25519 bcrypt_pbkdf

secret keys
remove hard coded urls (localhost)
email sending


Chores
update readme
create changelog
organize gemfile (dev, prod)
error pages
documentation

before production
bundle update
accessibility scan
security scan
robots.txt
cron tasks
set up service conig (apache, services, etc.)


docker
github branching
