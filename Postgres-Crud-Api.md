- setting at `config>database.yml`
```yml
production:
  <<: *default
  url: <%= ENV["MY_APP_DATABASE_URL"] %>
```