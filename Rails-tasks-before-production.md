## Needed for development

Add .ruby-version and .ruby-gemset files

#### Code Linter
* Add rubocop gem and configure (.rubocop.yml & .rubocop_todo.yml)

#### Debugging
* Add byebug gem

#### Security
* Add brakeman gem
* Add bundler-audit gem

#### Authentication (if needed)
* Add devise gem and configure

#### Testing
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

#### Continuous Integration
* Set up CircleCI (.circleci/config.yml)

## Needed for production mode

#### Variables for settings in dev/test/prod
* Add dotenv-rails gem (create .env.development, .env.test, and .env.production.local files as needed)

#### Database
* Add the mysql2 gem
* Set up config/database.yml to work with sqlite and mysql2 (depending on .env variables)

Organize the Gemfile into :development, :test, & :production sections

Create error and 404 pages (public/404.html, 500.html, etc.)

## Needed for deployment to servers

On the server, set up the various directories, Apache config, and service file for the new app.

#### Deployment
* Add capistrano gems
  * capistrano
  * capistrano-bundler
  * capistrano-rails
  * capistrano-rvm
* Add gems needed for capistrano
  * ed25519
  * bcrypt_pbkdf

Add rb-readline gem get rails console working

Generate secret key

Remove any hard coded urls (localhost, etc.)

Ensure that emails have a default sender and test that emails work (config/environments/production.rb)

Configure or remove the robots.txt file

Set up and install any cron tasks

## Chores before going live

update the README.md

Create a CHANGELOG.md

Create any needed documentation

Do a final bundle update

Request and accessibility scan

Request a security scan

