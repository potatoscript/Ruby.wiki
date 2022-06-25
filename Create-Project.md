- If you got anything just refer to `https://edgeguides.rubyonrails.org/active_record_migrations.html` 
- type `rails new projectName`
 - to run  type `rails s`
 - if you got problem to run due to the `txinfo` issue
   `remove the platforms option in the line gem 'tzinfo-data' in the `Genfile`
 - to set the init route `config -> routes.rb` and add root `home#index`
```ruby
Rails.application.routes.draw do
  get 'home/index'
  root 'home#index'
  # Define your application routes per the DSL in https://guides.rubyonrails.org/routing.html

  # Defines the root path route ("/")
  # root "articles#index"
end
```
 - to create your first webpage use `generator` by typing `rails g controller home index`
 - to create your first crud app use `scaffold` by typing `rails g scaffold tablename col_1:string col_2:sting`
   Next you need to push the data into the database via migration `rails db:migrate `

 - to include the bootstrap into your app go to `https://getbootstrap.com/docs/5.2/getting-started/introduction`
   copy the template and replace into your application.html.erb
 - to make a link to your page 
```ruby
<%= link_to 'Friend App', root_path, class:"navbar-brand" %> 
```

 - to create partial view for your nav bar
   - create a file and name it `_header.html.erb` 
   - add it into your `application.html.erb` in the Layout folder: with the keyword 'render' `<%= render 'home/header' %>`
 
  - Next go to the 'https://getbootstrap.com/docs/5.2/getting-started/introduction/'
    - look for the `NavBar` and copy the example you like into your header.html.erb






