osx 10.10.1  Jan 15, 2014



##[Rspec][guard-rspec]
For the [Rspec][guard-rspec] implementation add the following to the Gemfile (inside development group):  
```ruby
group :development do
    gem 'growl',                     
    gem 'guard',                     
    gem 'guard-rspec', require: false
end
```
After you bundle with the additions to the Gemfile, enter the folloing command to create a prepopulated Guardfile.  
```ruby
guard init rspec
```


##[Minitest][guard-minitest]
For the [Minitest][guard-minitest] implementation add the following to the Gemfile (inside development group):  
```ruby
group :development do
    gem 'growl',                        
    gem 'guard',                        
    gem 'guard-minitest', require: false
end
```
After you bundle with the additions to the Gemfile, enter the folloing command to create a prepopulated Guardfile.  

```ruby
guard init minitest
```



##Install [Guard][Guard]
The simplest way to install Guard is to use Bundler.  
Add Guard to a projects Gemfile and execute `bundle`.  

Outside of the context of app devopment `gem install guard` works just as well.
***

###Avoiding gem dependency issues
Running `bundle binstub guard` will create `bin/guard` in your project, which means running `bin/guard` (tab completion will save you a key stroke or two) will have the exact same result as `bundle exec guard`


##Install [Growl][Growl]
The [growl][growl_gem] gem is compatible with all versions of Growl and uses a command line tool [growlnotify][Growl] that must be separately downloaded and installed. The version of the command line tool must match your Growl version. The `growl` gem does **not** support multiple notification channels.

You have to download the installer for growlnotify from the [Growl download section][Growl].

To use growl you have to add it to your Gemfile and run bundler:
```ruby
group :development do
  gem 'growl'
end
```





[Growl]: http://growl.info/downloads
[growl_gem]: https://rubygems.org/gems/growl
[guard-minitest]: https://github.com/guard/guard-minitest
[guard-rspec]: https://github.com/guard/guard-rspec
[Guard]: https://github.com/guard/guard
[Bundler]: http://bundler.io/