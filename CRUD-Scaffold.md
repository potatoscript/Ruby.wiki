- use scaffold to create the CRUD page by typing `rails g scaffold tableName col_name:string col_name2:int `
  - https://edgeguides.rubyonrails.org/active_record_migrations.html#supported-types
- next we need a schema as a finished product to push into the database by typing
  `rails db:migrate`
- delete the ccs file that created by the scaffold which will effect with our boostrap
- the system will create the `resources :jobs` for us in the routes.rb and the controller and view for us



