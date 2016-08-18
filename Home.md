# Creating a local template
With this cookbook, you can include an `application.conf.erb` template file within the distribution artifact to 
configure environment specific variables like application secret.  
 
To include the .erb file in your distribution artifact, copy `conf/application.conf` file and paste it as 
`conf/application.conf.erb`. Then replace the environment specific values with variables. 

For example, replace `play.crypto.secret = "changeme"` with `play.crypto.secret = "<%= @secret %>"` in 
`conf/application.conf.erb` file, then pass the variable and its value using `conf_variables` 
attribute. The variable names in template must match variable names passed into `conf_variables`.
  
So if `conf/application.conf.erb` contained:

```ruby
play.crypto.secret = "<%= @secret %>"
```

And Play recipe was called with conf_local as true and conf_source defined:

```ruby
play 'https://example.com/dist/myapp-1.0.0.zip' do
  conf_local true
  conf_source 'conf/application.conf.erb'
  conf_variables(
    secret: 'abcdefghijk'
  )
  action :install
end
```

This would then result in creating/replacing `conf/application.conf` file with the variables replaced:

```ruby
play.crypto.secret = "abcdefghijk"
```

But if you prefer having the template in your own cookbook, e.g., 'mycookbook' then provide cookbook name and source:

```ruby
play 'https://example.com/dist/myapp-1.0.0.zip' do
  conf_cookbook 'mycookbook
  conf_source 'application.conf.erb' 
  conf_variables(
    secret: 'abcdefghijk'
  )
  action :install
end
```

Leaving both conf_local false and conf_cookbook nil will skip the application conf template process.
