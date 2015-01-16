#Rails from zero
*osx 10.10.1   |  Jan 14, 2015*

#Up and Running
Assumming dependencys: RVM of rbenv, Bundler, ....  

Create a new Rails app:  
```ruby
rails new <app_name>
```
if using Rspec:
```ruby
rails new <app_name> --skip-test-unit
```
*note: `-T `is equivilent to `--skip-test-unit`.  Both are only used at `rails new`.*  

Add gems to `Gemfile`:  

__[Minitest]__
```ruby
gem 'minitest-rails'
group :development do
    gem 'growl',                     
    gem 'guard',                     
    gem 'guard-minitest', require: false
end
```
####Or
__[Rspec]__  
```ruby
gem 'rspec-rails'
group :development do
    gem 'growl',                     
    gem 'guard',                     
    gem 'guard-rspec', require: false
end
```
With test frame work chosen and gems in place run:
```ruby
bin/bundle
```
Next (depending on the test-framework) run the installation generators:  

__[Minitest]__  
```ruby
rails generate minitest:install
```
This will add the `test_helper.rb` file to the `test` directory.  
```ruby
guard init minitest
```
####Or
__[Rspec]__  
```ruby
rails generate minitest:install
```
This adds the following files which are used for configuration:
    - .rspec
    - spec/spec_helper.rb
    - spec/rails_helper.rb  
```ruby
guard init rspec
```

***  

Start Guard:
```ruby
bundle exec guard
```

Write first test!  

***












#Generators

##Models

##Controllers





##Migrations
*What has been generated for you is just a starting point. You can add or remove from it as you see fit by editing the migration file.*

###Creating Tables
If the migration name is of the form "CreateXXX" and is followed by a list of column names and types then a migration creating the table XXX with the columns listed will be generated. For example:
`bin/rails generate migration CreateProducts name:string part_number:string`
generates:
```ruby
class CreateProducts < ActiveRecord::Migration
  def change
    create_table :products do |t|
      t.string :name
      t.string :part_number
    end
  end
end
```





###Changing / Modifing Tables
####Adding Columns
Generate an empty but corectly named migration file:  
`bin/rails generate migration AddPartNumberToProducts`
Include a list of column names and types:  
`bin/rails generate migration AddPartNumberToProducts part_number:string`
will generate:
```ruby
class AddPartNumberToProducts < ActiveRecord::Migration
  def change
    add_column :products, :part_number, :string
  end
end
```
Optionaly add an index on the new column, you can do that as well:
`bin/rails generate migration AddPartNumberToProducts part_number:string:index`
will generate:
```ruby
class AddPartNumberToProducts < ActiveRecord::Migration
  def change
    add_column :products, :part_number, :string
    add_index :products, :part_number
  end
end
```

####Removing Columns
Generate a migration for removing a column:
`bin/rails generate migration RemovePartNumberFromProducts part_number:string`
generates:
```ruby
class RemovePartNumberFromProducts < ActiveRecord::Migration
  def change
    remove_column :products, :part_number, :string
  end
end
```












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