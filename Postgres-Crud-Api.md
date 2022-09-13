- Create a project with postgresql database setting : `rails new projectName --database=postgresql --api`
- Install the pg driver: `gem install pg` and restart computer if necessary
- setting at `config>database.yml`
```yml
default: &default
  adapter: postgresql
  encoding: unicode
  # For details on connection pooling, see Rails configuration guide
  # https://guides.rubyonrails.org/configuring.html#database-pooling
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

development:
  adapter: postgresql
  database: rubyonrails
  host: localhost
  port: 5432
  user: potato
  password: potato

test:
  database: rubyonrails
  port: 5432
  user: potato
  password: potato

production:
  url: <%= ENV["MY_APP_DATABASE_URL"] %>
```
- Generate the scaffold : `rails g scaffold tableName col_name1:string col_name2:string`
- follow by updating the database: `rails db:migrate`