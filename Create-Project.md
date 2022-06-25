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