#Rails from zero
*osx 10.10.1   |  Jan 14, 2015*

#Up and Running
Assuming dependency: RVM of rbenv, Bundler, ....  

Create a new Rails app:  
```ruby
rails new <app_name>
```


if using Rspec:
```ruby
rails new <app_name> --skip-test-unit
```
*note: `-T `is equivalent to `--skip-test-unit`.  Both are only used on the `rails new` command.*  



Add gems to `Gemfile`:  

__[Minitest]__
```ruby
group :test, :development do
  gem 'pg'
  gem 'minitest-rails'
  gem 'capybara'
  gem 'launchy'
  gem 'growl',                     
  gem 'guard',                     
  gem 'guard-minitest', require: false
end
```

####Or

__[Rspec]__  
```ruby
group :test, :development do
  gem 'pg'
  gem 'rspec-rails'
  gem 'capybara'
  gem 'launchy'
  gem 'growl',                     
  gem 'guard',                     
  gem 'guard-rspec', require: false
end
```


With test frame work chosen and gems in place run:
```ruby
bin/bundle
```

Next (depending on the test-framework) run the installation generator:  

__[Minitest]__  
```ruby
rails generate minitest:install
```
This will add the `test_helper.rb` file to the `test` directory.  


####Or

__[Rspec]__

```ruby
rails generate rspec:install
```
This adds the following files which are used for configuration:
    - .rspec
    - spec/spec_helper.rb
    - spec/rails_helper.rb  


Guard generator:

```ruby
guard init rspec __or__ minitest
```

***  

##Postgres
Setup postgres in Production, Test and/or Development.  
By editing the adapter argument in `database.yml` the `rake db:create` and `rake db:migrate` take care of the rest.
Example: `config/database.yml`

```ruby
default: &default
  adapter: postgresql
  encoding: unicode
  pool: 5
  timeout: 5000

development:
  <<: *default
  database: dinner_dash_development

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: dinner_dash_test

production:
  adapter: postgresql
  database: dinner_dash
```


Create a the Dev Database named in the database.yml file.  
__`bin/rake db:create`__  
Run:
__`bin/rake db:migrate`__  
Creates the test Database named in the database.yml file and runs the migrations, creating the db tables in test and development databases.   

***

Start Guard:
```ruby
bundle exec guard
```

##Unicorn  
Unicorn in development.

##Rspec 



###Feature test ([Capybara])
Add a the named spec file in `spec/feature` directory.  
In the top of the new spec file:
```ruby
require 'spec_helper'
```

[Rspec feature tests] docs



##Capybara  
With `gem  'capybara'` in the `Gemfile` and bundled.  
Add `require 'capybara/rails'` to  
- if Rspec `spec/rails_helper.rb`  
- if Minitest `test/test_helper.rb`  
Add `include Capybara::DSL` to the given *integration* test file.

*Overview of DSL*   
- have_content '__'
- 





##Heroku
From the command line with in the project dir.
```ruby
Heroku create <app_name>
```
Rename command for an up and running app.
```
Heroku apps:rename <new_name>
```


##dotenv
With `gem 'dotenv'` in the `Gemfile` and bundled.  
Create a `.env` file in the application root.
Add secrets to `.env` file.

```ruby
MAPS_KEY=<key>
```

In the `secrets.yml` file
Add the secret to each development environment.  

Example:
```ruby
development:
  secret_key_base: 51c002fa4674c4ac46cfdb2fb5360bbf535f5737b03c6c496baf0d7d86e088acf8f44f114bb1dcab58d6dc5e0e7b789c966ad8018dd20724deb23570fc0ef66b
  maps_key: <%= ENV["MAPS_KEY"] %>

test:
  secret_key_base: 674d62375c0a9548dea1b5b5608cfdf56cb400fe9d536f1f501eb9313c072eba3bfab22769514920ef6f7ed458f0f07a629530709e55df06e94fb970835b5874
  maps_key: <%= ENV["MAPS_KEY"] %>

production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
  maps_key: <%= ENV["MAPS_KEY"] %>
```

##Controllers
CRUD standards and best practices.
###before_actions


##Models

###Validations
Model validation syntax:

```ruby
class Article < ActiveRecord::Base
  belongs_to :articles
  validates :title, presence: true,
                    length: { minimum: 5 }
end
```


##Sessions
What is where and what things look like.
A session is lives in the browsers momory when parts of it ar esaved they are saved in a cookie

Cookies can not be shard

saving a shopping cart in a cookie would intail storing the item id and and user id.

cookie stored carts are more fraginle but more consistantly stored. db carts require db interactions. 



###Authentication


###Authorization


####Cancancan (don't use, find an other strategy)

##[Routing]
Standards and options.

##Params

##Views  
###Partials
[Rails guides][partials]  

Passing Local Variables into partials:

```ruby
<%= render partial: "form", locals: {zone: @zone} %
```

A partial can use its own layout file, just as a view can use a layout. For example, you might call a partial like this:

```ruby
<%= render partial: "link_area", layout: "graybar" %
```

This would look for a partial named _link_area.html.erb and render it using the layout _graybar.html.erb. Note that layouts for partials follow the same leading-underscore naming as regular partials, and are placed in the same folder with the partial that they belong to (not in the master layouts folder).



You can also pass in arbitrary local variables to any partial you are rendering with the locals: {} option:

```ruby
<%= render partial: "product", collection: @products,
           as: :item, locals: {title: "Products Page"} %
```


###Forms  

```
<%= form_for :article do |f| %>
  <p>
    <%= f.label :title %><br>
    <%= f.text_field :title %>
  </p>
 
  <p>
    <%= f.label :text %><br>
    <%= f.text_area :text %>
  </p>
 
  <p>
    <%= f.submit %>
  </p>
<% end %>
```

###Flash Messages


###Links
```ruby
<%= link_to "GOOGLE", "http://www.google.com", target: "_blank", class: "btn btn-large btn-primary" %
```

`button_to`













[Routing]: http://edgeguides.rubyonrails.org/routing.html
[factory_girl]: https://github.com/thoughtbot/factory_girl
[Guard]: https://github.com/guard/guard
[guard-rspec]: https://github.com/guard/guard-rspec
[guard-minitest]: https://github.com/guard/guard-minitest
[Growl]: http://growl.info/downloads
[growl_gem]: https://rubygems.org/gems/growl
[Bundler]: http://bundler.io/
[Minitest]: https://github.com/blowmage/minitest-rails
[Rspec]: https://github.com/rspec/rspec-rails
[Command line options]: https://github.com/guard/guard/wiki/Command-line-options-for-Guard
[pry]: http://pryrepl.org/
[partials]: http://guides.rubyonrails.org/layouts_and_rendering.html#using-partials
[Rspec feature tests]: https://github.com/rspec/rspec-rails#feature-specs
[Capybara]: https://github.com/jnicklas/capybara
