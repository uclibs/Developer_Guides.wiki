## Needed for development

.ruby-version, .ruby-gemset

Debugging
* Add byebug gem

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

Security
* Add brakeman gem
* Add bundler-audit gem

Continuous Integration
* Set up Circleci

Linter
* rubocop configure

Authentication
* devise

Needed for production 
* Add dotenv-rails
* capistrano, capistrano-bundler, capistrano-rails, capistrano-rvm
* mysql2
* rb-readline
ed25519 bcrypt_pbkdf

For deployment
dotenv
mysql support
secret keys
remove hard coded urls (localhost)
capistrano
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
